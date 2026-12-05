# Telegram 13.4.3 (build 74031, `org.telegram.messenger`) audit

Source: APKMirror bundle `org.telegram.messenger 13.4.3 (74031)`, `base.apk` DEX files.
Method: pure-Python DEX parser (`tools/dex-audit/dexlib.py`); each target identified by method
signature + body (field reads, call graph, string constants) and checked to be unique in its owner.
Re-check with: `python3 tools/dex-audit/verify_fingerprints.py <dex_dir> Telegram1343`.

R8 now puts the app classes in the default package, so all 13.3.1 `Lorg/telegram/messenger/xx;`
owners are gone (3 of 276 older fingerprints still match).

| Role | 13.4.3 target |
| --- | --- |
| MessagesController | `d87` |
| UserConfig | `b4c` |
| MessageObject | `yz6` |
| SendMessagesHelper | `j2a` |
| StoriesController | `nza` |
| FileLoadOperation | `v64` |

## Patches updated (13.4.3 + 13.3.1 via `TELEGRAM_COMPATIBILITY_LATEST`)
Remove ads, Unlock Premium (core gates), Hide typing indicator, Anti-screenshot notification,
Bypass content restrictions, Bypass channel restrictions, Hide Stories read status,
Voice to music, Download speed boost, Bypass integrity check, Anti-delete messages, Anti-disappearing media,
Disable auto-update, Disable telemetry and analytics, Disable channel switching (Normal build only).

* Download boost: in 13.4.3 `v64.o` / `v64.p` are **bytes** (`iput-byte`), not ints - separate branch.
* Bypass integrity: existing SafetyNet (`uc6.u1`) and `ConnectionsManager.<init>(I)` call-site
  fingerprints still match unchanged; only the compat target was added.

## Other 13.4.3 notes
* Anti-disappearing media: classifier `yz6.m5()Z` (secret/TTL media check, same role as 13.3.1 `jj.m5`),
  close method `SecretMediaViewer.c(ZZ)Z` (was `e(ZZ)Z`). Fields `o1` (callback) / `g0` (message) are unchanged.
* Disable auto-update: the cached update object is static `Lj8a;->e1`. Every `sput-object` to it is turned into a
  `nop` (no register is touched), and `d87.L(Z)V` (checkPromoInfoInternal / proxy sponsor) returns early.
* Disable telemetry: 13.4.3 bundles no Firebase Analytics / Crashlytics / App Center, so only the manifest
  part of the patch has any effect (as designed - the bytecode hooks are optional).
* Disable channel switching: still a no-op, exactly like before.

## Not updated
* **Morphe Settings** (settings row + forwarding runtime). It needs (a) the settings-screen row builder,
  which is no longer a static `(Self, ArrayList)V` method in 13.4.3, and (b) ~20 R8 class/member names that the
  extension's `MorpheForwardingRuntime` resolves by reflection. These could not be verified safely from the
  13.4.3 APK alone; a wrong row type would crash the Settings screen. Structural matching against the 13.3.1
  APK would be needed.
* Telegram Web / Plus were not audited.

## Anti-delete on 13.4.3 (how it works)
* `d87.X3` (processUpdateArray): before the `iget-object ...messages` that feeds each of the two remote-delete
  `ArrayList.addAll` calls, the per-dialog entry is removed from the delete map (`bd6.l(J)V`, androidx
  LongSparseArray remove). The old trick of replacing `addAll` itself cannot be used: in this build the
  low half of the map key register is overwritten by that `iget`.
* `d87.a0(JJArrayList)V` (deleteMessagesByPush, only called by the MESSAGE_DELETED push handler): `return-void`.
* `PushListenerController.lambda$processRemoteMessage$6`: the false-flag `xk7.M(bd6, Z)V` call
  (removeDeletedMessagesFromNotifications) is replaced by `nop`; the READ_REACTION call (flag true) is kept.
* Local deletes use different paths and are untouched.

## Not verified
Not compiled (no Gradle/Kotlin in the audit sandbox) and not run through the Morphe patcher.
