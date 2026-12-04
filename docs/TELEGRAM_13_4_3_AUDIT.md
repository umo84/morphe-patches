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
Voice to music, Download speed boost, Bypass integrity check.

* Download boost: in 13.4.3 `v64.o` / `v64.p` are **bytes** (`iput-byte`), not ints - separate branch.
* Bypass integrity: existing SafetyNet (`uc6.u1`) and `ConnectionsManager.<init>(I)` call-site
  fingerprints still match unchanged; only the compat target was added.

## Not updated (still 13.3.1 only - need more reverse engineering)
Anti-delete (R8 map/notification classes hard-coded per build), Anti-disappearing media,
Disable auto-update, Disable telemetry, Disable channel switching, Morphe Settings (row builder +
Application hook are R8-name based). Unlock Premium's optional extras (translation toggles,
device performance class) are silently skipped on 13.4.3. Telegram Web / Plus not audited.

## Not verified
Not compiled (no Gradle/Kotlin in the audit sandbox) and not run through the Morphe patcher.
