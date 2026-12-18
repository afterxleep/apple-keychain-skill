---
name: apple-keychain
description: Use before writing, changing or debugging Keychain code (SecItem, access groups, entitlements, signing) in macOS or iOS apps, or when keychain password prompts, -34018, or lost or duplicate items show up.
---

# Apple Keychain: no prompts, no lost items

Almost every keychain mess on the Mac (a password dialog on each build, "Always Allow" that never sticks, items that vanish or duplicate, error -34018) comes from two facts that are easy to miss:

1. **macOS has two keychains behind the same SecItem API.** The legacy *file-based* keychain (login.keychain) guards each item with an ACL tied to the code signature of the program that created it. The *data protection* keychain (the only one on iOS) grants access by entitlement (keychain access groups) and has no per-app ACL dialog. On macOS, SecItem talks to the file-based one unless the call opts in. Apple's guidance is to opt in on every keychain operation.
2. **To the keychain, an app is its code signature.** An unsigned build has no identity at all, and an ad hoc build ("Sign to Run Locally" in Xcode) has one tied to that exact binary, so every rebuild is a brand-new app. On the file-based keychain that means a password prompt per item, per rebuild. On the data protection keychain it means no valid entitlements, so calls fail with -34018.

So the fix is rarely inside the SecItem call. It is: target the data protection keychain, sign every build with the same team identity, and route all access through one small wrapper.

Work in this order: diagnose (1), pick the keychain (2), fix signing (3), then code (4 onward). Do not patch code before step 1 has told you which failure you have.

Working on iOS, iPadOS, tvOS, watchOS or visionOS? Sections 6, 9 and 10 are Mac-only. Read section 12 before section 1, because the diagnose commands differ there.

## 1. Diagnose before touching code

```bash
APP="/path/to/Build/Products/Debug/MyApp.app"    # or a bare binary
codesign --display -vv "$APP" 2>&1 | grep -E 'Identifier|TeamIdentifier|Authority|Signature'
codesign --display -r - "$APP" 2>&1               # designated requirement
codesign --display --entitlements - "$APP" 2>&1   # what the binary really claims
ls -l "$APP/Contents/embedded.provisionprofile"
security cms -D -i "$APP/Contents/embedded.provisionprofile" | plutil -p - | grep -A12 '"Entitlements"'
security find-identity -v -p codesigning          # identities available on this Mac
security find-generic-password -s "<service>" 2>&1 | head -20   # attributes only
```

How to read it:

- `Signature=adhoc`, `TeamIdentifier=not set`, or a designated requirement containing `cdhash`: the build has no stable identity. This is the cause of repeating prompts. Fix signing (section 3).
- No `com.apple.application-identifier` (macOS) or `application-identifier` (iOS), or no embedded profile: the data protection keychain is unavailable and returns -34018.
- Every restricted entitlement the binary claims (App ID, team ID, `keychain-access-groups`) must appear in the profile's `Entitlements`. The profile may use a wildcard such as `TEAMID.*`.
- `security find-generic-password` finds the app's item: the item lives in the file-based keychain, so at least one call is missing the opt-in flag (the `security` tool is focused on the file-based keychain).
- Always check the built product, never the `.entitlements` file. Build settings can strip or rewrite what ends up in the signature.

Never run `security find-generic-password -w` or `-g`, or `security dump-keychain -d`. They print secrets and raise the very prompt you are trying to remove. Never delete or reset the user's keychains to "start clean".

## 2. Pick the keychain

| Program | Use |
|---|---|
| Mac app, app extension, login item, menu bar app | Data protection keychain |
| Anything on iOS, Mac Catalyst, iOS app on Mac | Data protection keychain (the only option) |
| Command-line tool run by the user | File-based keychain with a stable signature (section 6), or wrap the tool in an app-like bundle with a provisioning profile to use data protection |
| launchd daemon, system extension, anything outside a user login session | File-based keychain only. Data protection is not available there |

Default to data protection whenever the program can use it. It behaves the same on every Apple platform and is the only place Touch ID protection, Secure Enclave keys and iCloud Keychain work. The opt-in key needs macOS 10.15 or later. Only stay on the file-based keychain to read items that already live there, and then migrate (section 10).

## 3. Signing rules (this is where prompts are born)

For any target that touches the keychain:

- Sign Debug and Release with a real team identity (`DEVELOPMENT_TEAM` set, automatic signing, "Apple Development" for local builds). Run the diagnose commands after the build to confirm.
- Never "fix" a signing error with `CODE_SIGN_IDENTITY="-"`, `CODE_SIGNING_ALLOWED=NO`, `CODE_SIGNING_REQUIRED=NO` or "Sign to Run Locally". The build succeeds and the keychain breaks. If no identity is available, stop and tell the user what is missing.
- Check test targets and build scripts too. A test action or packaging script that re-signs the app ad hoc undoes everything.
- **Release needs its own profile.** A build signed with Developer ID needs a Developer ID provisioning profile embedded, the same way Debug needs a development one. "Works in Debug, -34018 or dies at launch in the notarized build" is a missing or wrong profile. Run section 1 on the shipped artifact, not only the Debug build.
- Never add `keychain-access-groups` or the App ID entitlement by hand without a profile that authorizes it. macOS refuses to launch the app at all: the crash report says `Code Signature Invalid` and the system log says `Unsatisfied entitlements`.
- After editing an entitlements file, normalise it with `plutil -convert xml1 MyApp.entitlements`. Comments, odd line endings or stray whitespace in a key can turn a valid entitlement into an unauthorized one.
- Keep bundle ID and team stable. Access to data protection items depends on `TEAMID.bundleID`; changing either one orphans existing items.
- SwiftPM (`swift build`, `swift run`) produces ad hoc binaries. Re-sign after building: `codesign --force --sign "Apple Development: Name (ID)" --identifier com.example.tool .build/debug/tool`.
- Entitlements go on the main executable of each app or extension, never on nested libraries or frameworks. A library gets the keychain access of its host process. A nested helper executable that needs restricted entitlements needs its own App ID and its own profile.

## 4. Data protection keychain setup

**Entitlements.** The keychain entitlements are restricted: a provisioning profile has to authorize them. In Xcode, add the **Keychain Sharing** capability to the target (Signing & Capabilities). That adds `keychain-access-groups` and makes Xcode provision and embed a profile, which a Mac app with no restricted entitlements otherwise does not have. Xcode stores each group with the `$(AppIdentifierPrefix)` build variable in front, even though the UI hides it.

```xml
<key>keychain-access-groups</key>
<array>
    <string>$(AppIdentifierPrefix)com.example.MyApp</string>
</array>
```

**The wrapper.** One type owns every SecItem call. Scattered calls are how one of them ends up without the flag.

```swift
import Foundation
import Security

struct KeychainError: Error, CustomStringConvertible {
    let status: OSStatus
    var description: String {
        "Keychain error \(status): \(SecCopyErrorMessageString(status, nil) as String? ?? "unknown")"
    }
}

struct KeychainStore {
    let service: String          // constant, e.g. the bundle ID
    var accessGroup: String?     // full "TEAMID.group"; nil = default group

    private func base(_ account: String) -> [CFString: Any] {
        var query: [CFString: Any] = [
            kSecClass: kSecClassGenericPassword,
            kSecAttrService: service,
            kSecAttrAccount: account,
            kSecUseDataProtectionKeychain: true,   // on EVERY call
        ]
        if let accessGroup { query[kSecAttrAccessGroup] = accessGroup }
        return query
    }

    func read(_ account: String) throws -> Data? {
        var query = base(account)
        query[kSecReturnData] = true
        query[kSecMatchLimit] = kSecMatchLimitOne
        var result: CFTypeRef?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        if status == errSecItemNotFound { return nil }
        guard status == errSecSuccess else { throw KeychainError(status: status) }
        return result as? Data
    }

    func write(_ data: Data, account: String) throws {
        var status = SecItemUpdate(base(account) as CFDictionary,
                                   [kSecValueData: data] as CFDictionary)
        if status == errSecItemNotFound {
            var query = base(account)
            query[kSecValueData] = data
            query[kSecAttrAccessible] = kSecAttrAccessibleAfterFirstUnlock
            status = SecItemAdd(query as CFDictionary, nil)
            if status == errSecDuplicateItem {   // lost a race, update instead
                status = SecItemUpdate(base(account) as CFDictionary,
                                       [kSecValueData: data] as CFDictionary)
            }
        }
        guard status == errSecSuccess else { throw KeychainError(status: status) }
    }

    func delete(_ account: String) throws {
        let status = SecItemDelete(base(account) as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError(status: status)
        }
    }
}
```

Rules the wrapper encodes, and why:

- **The flag goes on add, read, update and delete.** One call without it hits the file-based keychain: the read finds nothing, the add creates a twin in login.keychain, and the prompts come back. Other platforms ignore the flag, so keep it everywhere.
- **A generic password is identified by service + account, plus access group and the synchronizable flag.** Keep service and account constant. Never put a build number, configuration, path or timestamp in them. Other attributes do not make an item unique: a query that filters on one can report "not found" while the add then fails as a duplicate.
- **Update first, add second.** Never delete and re-add to save a value.
- **Protection is decided at add time.** `kSecAttrAccessControl` cannot be changed by an update at all. `kSecAttrAccessible` should be set when adding and then left alone. Use `AfterFirstUnlock` for anything read in the background or at login, `WhenUnlocked` (the default) for foreground-only secrets, and the most restrictive value that works.
- **A failed read is not a missing item.** Only `errSecItemNotFound` means missing. On `errSecInteractionNotAllowed` (-25308), `errSecAuthFailed` (-25293) or a user cancel (-128), keep the item and retry later. "Read failed, so delete and reset" is how users lose their login.
- **Always state `kSecMatchLimit` on reads, and delete by full identity.** Defaults differ between calls and between the two keychains. A broad delete without the data protection flag can remove other apps' items from the login keychain.
- **Surface the OSStatus.** Never collapse errors to nil or false. The number is the diagnosis.
- **Read once, keep it in memory.** Do not read from view bodies, initializers that run repeatedly, timers or per-request paths. Related secrets go in one item as one encoded blob, so the worst case is one access.

## 5. Access groups and sharing

- The system builds the app's group list in this order: `keychain-access-groups` entries, then the App ID (`TEAMID.bundleID`), then app groups. The **first** entry is where new items go when no group is given. A query with no group searches all of them.
- Because of that, never reorder or remove existing entries. New items would land in a different group and old ones become invisible. Migrate items first with one `SecItemUpdate` that changes `kSecAttrAccessGroup`.
- For items shared between an app and its extension or helper: add the same group to **each** target's Keychain Sharing capability and pass that group explicitly as `kSecAttrAccessGroup` on every call. Do not rely on defaults when more than one group exists.
- In code the group is the full string with the team prefix (`ABCDE12345.com.example.shared`). Do not hardcode the team ID: put `$(AppIdentifierPrefix)com.example.shared` in an Info.plist key and read it from the bundle.
- Asking for a group the app does not belong to returns -34018 on add and "not found" on read.
- Sharing only works inside one team.
- **On the Mac, do not use an app group as a keychain access group.** It only works when a profile validates every entitlement the app claims, and Apple's older pages still call it unsupported. Use `keychain-access-groups`. On iOS it works (section 12).
- **An unauthorized app group breaks the keychain.** If a Mac app claims `com.apple.security.application-groups` and no profile authorizes that claim, the app still launches but macOS clears its "entitlements validated" flag, and the data protection keychain then fails even though the keychain entitlements look right. For new code use a `group.` ID registered to the team so the profile can authorize it. To check, the user runs `sudo launchctl procinfo $(pgrep MyApp)` and looks for `entitlements validated` under code signing info.
- Setting `kSecAttrSynchronizable` (iCloud Keychain) also selects the data protection keychain and is part of the item's identity. Decide once per item and never flip it.

## 6. File-based keychain recipe (CLI tools, daemons)

When data protection is not an option, prompts are avoided by keeping the program inside the item's access control:

- **Stable signature with a Team ID** (Apple Development or Developer ID). macOS recognizes "the same code" across versions through the designated requirement. Since macOS 10.12 the keychain also partitions items so code from one team cannot read items created by another. Ad hoc builds fail both checks on every rebuild.
- **Let the program create its own items.** The creator is trusted automatically. Do not seed items with `security add-generic-password`: the item then belongs to the `security` tool and the app prompts on first read. `-T /path/to/app` alone is often not enough because of partitioning, and changing a partition list requires the user's keychain password.
- **Separate dev and release items.** An Apple Development build and a Developer ID or Mac App Store build have incompatible designated requirements, so one reading the other's item prompts, and a dev build can overwrite a real credential. Give dev builds their own service name (for example `com.example.tool.dev`). Developer ID and Mac App Store builds signed by Xcode are compatible with each other.
- **One item, one read per process.** Each item can prompt separately.
- A self-signed local certificate gives a stable designated requirement but no Team ID. It is a fallback for contributors without an Apple developer account and may still prompt on the partition check. Treat it as unverified until tested on the machine.
- Never ship `-A` / "allow all applications" access to make a prompt go away.
- Do not copy keychain files between machines or CI images. From macOS 26.4 a keychain file can depend on a separate protected file outside it, so the copy may be unusable.
- For local development, consider not using the keychain at all: put storage behind a protocol and let dev builds read the secret from an environment variable or a file outside the repo.

## 7. Tests

- `swift test` and library (non-hosted) test bundles have no entitlements. Data protection calls fail there with -34018. That is expected, not a bug to work around with unsigned builds.
- Put storage behind a protocol (`SecretStore`) with the keychain implementation and an in-memory fake. Unit tests use the fake.
- Real keychain tests go in an Xcode test target hosted in an app (General > Host Application) that carries the entitlements. Use a unique service name per test run and delete in teardown.
- UI tests: pass credentials through launch arguments or a file the app prefers over the keychain, instead of pre-seeding the keychain.
- iOS Simulator: wipe a simulator's keychain between runs with `xcrun simctl keychain <device> reset`. More on iOS in section 12.

## 8. Touch ID and Face ID items

- `SecAccessControl` (`.userPresence`, `.biometryCurrentSet`) requires the data protection keychain. Without the flag on macOS it fails with -34018.
- Create the access control with `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` unless there is a reason not to. Such an item cannot be saved without a device passcode, becomes unavailable if the passcode is removed, never syncs to iCloud and does not move to a new device. `.userPresence` falls back to the passcode when biometrics are not available.
- With no context supplied, each protected read creates its own authentication and prompts. To prompt once: create one `LAContext`, pass it as `kSecUseAuthenticationContext` on every call, and keep it alive. Apple documents that an already-authenticated context succeeds without asking again.
- `touchIDAuthenticationAllowableReuseDuration` is about reusing a recent device unlock, not about reusing your context. Do not rely on it to suppress prompts between reads.
- The robust design is still one protected item (or one query) read once and kept in memory. There is an unanswered developer report of separate items prompting separately even with a shared context.
- Read protected items only on an explicit user action, never implicitly at launch or in a loop.
- To search without ever prompting, add `kSecUseAuthenticationUI: kSecUseAuthenticationUISkip` to the query. Protected items are skipped silently.
- To learn whether a protected item exists, query with an `LAContext` whose `interactionNotAllowed` is true and treat `errSecInteractionNotAllowed` as "exists, needs authentication". Apple documents that property only briefly, so test it on the target OS before relying on it.

## 9. Prompts that belong to the build machine, not the app

- **"codesign wants to sign using key ..."**: the signing key's own ACL in the login keychain. The user fixes it once by choosing Always Allow, or by running `security set-key-partition-list -S "apple:" -l "Apple Development: Name (ID)"` themselves.
- **`errSecInternalComponent` from codesign or xcodebuild over SSH or headless**: the login keychain is locked and there is no GUI to ask. It needs `security unlock-keychain` in the same session. Other causes: certificate and private key in different keychains, a missing intermediate certificate, running the build with sudo.
- A user-run tool that uses the data protection keychain over SSH hits the same lock. Unlocking the login keychain with `security unlock-keychain` unlocks it too.
- All of these need the user's login password. Never ask for it, store it or pass it on a command line. Give the user the command and wait.

## 10. Moving existing items off the file-based keychain

Do it once, at launch, guarded by a UserDefaults flag so a denied prompt does not repeat forever:

1. Read the old item with a query that has **no** data protection flag (this may show one last prompt).
2. Write it through the wrapper.
3. Delete the old item with the same legacy query, by full service + account.
4. Set the flag whether or not an old item existed.

## 11. Symptom to cause

| Symptom | Cause | Fix |
|---|---|---|
| "X wants to use your confidential information stored in ..." on each build | File-based keychain plus ad hoc or changing signature | Sections 3 and 4 |
| Same dialog, once, right after fixing signing or switching Debug to Release | Item was created by a different identity | Expected. Always Allow once, or migrate (section 10) |
| -34018 `errSecMissingEntitlement` | Unsigned or ad hoc build, no profile, group not in entitlements, access control without the flag, CLI or unhosted test | Sections 1, 3, 4, 7 |
| -34018 although entitlements and profile look right | Unauthorized app group cleared the "entitlements validated" flag | Section 5 |
| App dies at launch, `Code Signature Invalid`, log says `Unsatisfied entitlements` | Restricted entitlement claimed without a matching profile, wrong or expired profile, malformed entitlements file | Sections 1 and 3 |
| Works in Debug, fails in the notarized build | No Developer ID profile embedded | Section 3 |
| -25300 not found, but the item was saved | Different keychain (flag missing on one call), different access group, changed bundle ID or team, service or account drift | Sections 4 and 5 |
| -25299 duplicate on add | Same service + account already exists | Update instead of add |
| -25308 interaction not allowed | Locked, or item not available in this state | Keep the item, retry, check accessibility |
| Item visible in Keychain Access under "login" | Written without the flag | Section 4, then section 10 |
| Extension cannot see the app's item | Group missing on one target, or default group used | Section 5 |
| -34018 on the iOS Simulator only | App ID missing from the simulated entitlements inside the binary | Section 12 |
| -25308 on iOS in the background or right after a reboot | Item is "when unlocked", or the device has not been unlocked since boot | Section 12 |
| Signed out after moving to a new iPhone | A `ThisDeviceOnly` item did not migrate | Expected. Section 12 |
| Items gone after a team change or app transfer | Access groups depend on the App ID prefix | Section 12 |

For launch failures, this shows the reason: `log show --last 5m --predicate 'subsystem == "com.apple.ManagedClient" AND category == "ProvisioningProfiles"'`.

## 12. iOS, iPadOS, tvOS, watchOS and visionOS

There is one keychain here, the data protection one, and no per-app password dialog. The failures are different: missing entitlements, the wrong access group, and reads while the device is locked. Sections 4, 5, 7 and 8 apply unchanged. Keep `kSecUseDataProtectionKeychain` in the code: these platforms ignore it, and the same code then works on the Mac.

**Diagnose**

- Device build: `codesign --display --entitlements - MyApp.app`. The App ID key is `application-identifier`, with no `com.apple.` prefix (a Mac Catalyst app carries both). The profile sits at `MyApp.app/embedded.mobileprovision`; dump it with `security cms -D -i`.
- Simulator build: `codesign` shows only `get-task-allow`, and that is normal. The entitlements the simulator uses are stored inside the binary: `otool -s __TEXT __entitlements -V MyApp.app/MyApp`. If the App ID is missing there, the keychain returns -34018 on the simulator. Check this first when a build made with signing switched off fails on the simulator only.
- On these platforms every entitlement must be authorized by the profile. There are no exceptions as on the Mac. Let automatic signing manage it.
- Adding a throwaway keychain group to get a simulator working changes the default group, so items land somewhere else. Remove it before shipping.

**Extensions and app groups**

- Every extension (widget, share, notification service, watch app) has its own App ID and so its own default group. An item the app saved without naming a group is invisible to them. Use one shared group on every target and pass it explicitly (section 5).
- On iOS an app group (`group.com.example.suite`) also works as a keychain access group without being listed under `keychain-access-groups`. It has no team prefix and can never be the default group, so always pass it explicitly.

**Locked devices and background work**

- The default accessibility is "when unlocked". Anything that runs while the device is locked (push handling, background refresh, location updates) gets -25308. Give those items `kSecAttrAccessibleAfterFirstUnlock` when adding them.
- Even then the app can be launched after a reboot before the user has unlocked once. Handle -25308 by backing off and retrying. Never treat it as "signed out" and never delete.
- Do not check `isProtectedDataAvailable` first and then read. The state can change in between. Make the call and handle the error.

**Backups, new phones and reinstalls**

- Accessibility values ending in `ThisDeviceOnly` stay on the device: not in iCloud Keychain, and not carried to a new device from a backup. "Not found" on a restored phone is expected for those, so treat it as signed out.
- Keychain items may survive deleting the app. Apple does not document or guarantee it either way, so never depend on it. To avoid picking up a stale token after a reinstall, clear the app's items on first launch, tracked with a UserDefaults flag.

**Face ID**

- Add `NSFaceIDUsageDescription` to Info.plist whenever an item is protected with biometrics. Without it the system will not let the app use Face ID. Touch ID needs no such string.
- Set the explanation shown on the sheet through `localizedReason` on the `LAContext` passed with the query.
- In the Simulator, enroll and trigger matches from the Features menu to test both outcomes.

**Team changes and app transfers**

- Items in `keychain-access-groups` and App ID groups depend on the App ID prefix. Changing the prefix or transferring the app to another team makes them unreachable. Before either, ship a version that moves items into an app-group keychain group, which survives the move, and give users time to run it.
- Test keychain changes as an update, not a fresh install: install the shipping version, create items, then run the new build over it.

## 13. Done means

- [ ] `codesign --display -vv` on the built product shows a TeamIdentifier and no `adhoc`; the designated requirement has no `cdhash`.
- [ ] Entitlements on the built product show the App ID and the expected groups with a real team prefix, a profile is embedded, and the profile authorizes each of them.
- [ ] The same holds for the Release or notarized build.
- [ ] On iOS: tested as an update over the previous build, and on a locked device for anything that runs in the background.
- [ ] A search of the codebase finds SecItem calls only inside the wrapper, and `kSecUseDataProtectionKeychain` on all of them.
- [ ] Build twice, launch twice: zero dialogs, and the second launch reads what the first one wrote.
- [ ] `security find-generic-password -s <service>` no longer finds the app's item.
- [ ] No build setting or script disables or replaces signing.

If a step needs something only the user has (a signing certificate, the team, a password, a click on Always Allow), say exactly what is needed and stop. Do not route around it.

## Sources

Checked against Apple's pages on 2026-12-18. Revision dates are the ones Apple shows; if a page is newer than the date here, re-check the section that leans on it.

- TN3137, On Mac keychain APIs and implementations (rev. 2026-09-24): https://developer.apple.com/documentation/technotes/tn3137-on-mac-keychains
- kSecUseDataProtectionKeychain: https://developer.apple.com/documentation/security/ksecusedataprotectionkeychain
- SecItem: Fundamentals (rev. 2025-05-28): https://developer.apple.com/forums/thread/724023
- SecItem: Pitfalls and Best Practices (rev. 2026-08-31): https://developer.apple.com/forums/thread/724013
- errSecDuplicateItem, uniqueness per item class: https://developer.apple.com/documentation/security/errsecduplicateitem
- Sharing access to keychain items among a collection of apps: https://developer.apple.com/documentation/security/sharing-access-to-keychain-items-among-a-collection-of-apps
- Configuring keychain sharing: https://developer.apple.com/documentation/xcode/configuring-keychain-sharing
- Restricting keychain item accessibility: https://developer.apple.com/documentation/security/restricting-keychain-item-accessibility
- kSecUseAuthenticationContext: https://developer.apple.com/documentation/security/ksecuseauthenticationcontext
- Accessing Keychain Items with Face ID or Touch ID: https://developer.apple.com/documentation/localauthentication/accessing-keychain-items-with-face-id-or-touch-id
- TN3125, Inside Code Signing: Provisioning Profiles (rev. 2024-02-06): https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles
- TN3127, Inside Code Signing: Requirements (rev. 2024-04-02): https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements
- Signing a daemon with a restricted entitlement: https://developer.apple.com/documentation/xcode/signing-a-daemon-with-a-restricted-entitlement
- Supported capabilities (macOS): https://developer.apple.com/help/account/reference/supported-capabilities-macos
- Troubleshooting -34018 Keychain Errors: https://developer.apple.com/forums/thread/114456
- Resolving Code Signing Crashes on Launch (rev. 2024-02-20): https://developer.apple.com/forums/thread/706427
- Resolving errSecInternalComponent errors during code signing (rev. 2026-07-06): https://developer.apple.com/forums/thread/712005
- App Groups: macOS vs iOS (rev. 2025-02-25): https://developer.apple.com/forums/thread/721701
- App ID Prefix Change and Keychain Access (rev. 2026-04-07): https://developer.apple.com/forums/thread/706128
- Error -34018 calling SecItemCopyMatching, simulator entitlements: https://developer.apple.com/forums/thread/733449
- TestFlight, Provisioning Profiles, and the Mac App Store: https://developer.apple.com/forums/thread/733942
