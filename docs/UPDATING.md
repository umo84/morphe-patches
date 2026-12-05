# Updating the Telegram patches for a new release

Telegram's code is obfuscated (R8) and the names change on most releases. Two scripts (pure Python 3, run in
Termux after `pkg install python`) do the hard part. Both accept the `.apkm` bundle straight from APKMirror.

## 1. Check what still works
    python3 tools/dex-audit/check_update.py /path/to/telegram.apkm
Prints `OK` / `BROKEN` per patch (and the reason). It checks the fingerprints AND that each hooked method still
"looks like" the original (field reads, strings, called types), because R8 can reuse the same short name for a
different method.

* **All OK** -> add one line to `TELEGRAM_COMPATIBILITY_LATEST` in
  `patches/src/main/kotlin/app/template/patches/shared/Constants.kt`:
  `AppTarget(version = "X.Y.Z", versionCode = <versioncode from info.json inside the .apkm>),`
  Commit, push, run **Build Test MPP**, test on a phone.
* **BROKEN** -> go to step 2.

## 2. Find the new names
    python3 tools/dex-audit/discover.py /path/to/telegram.apkm --kotlin 1345
Finds every hook by what the code does and prints a ready-made Kotlin block (`Telegram1345...`) plus the extra
names the patches hard-code (delete-map class, notification owner, update-cache field, ...).
Paste the block at the end of `TelegramFingerprints.kt`, then:
1. For hooks whose class+name+signature did not change, delete the duplicate from the new block (the older
   fingerprint still matches). Duplicates in *list-based* patches would be applied twice.
2. In each patch add the new fingerprint at the **front** of its `?:` chain / list (see the 1344 entries).
3. Anti-delete: add a new `AntiDeleteBuild(...)` entry (new `ProcessUpdateArray`, `DeleteMessagesByPush`,
   `mapClass`, `notificationOwner`). Anti-disappearing media: add the new MessageObject class to the
   `current1331` class set.
4. `python3 tools/dex-audit/verify_fingerprints.py <dex_dir> Telegram1345` and run `check_update.py` again.

## Caveats
* "OK" is not a runtime guarantee - always test the patched app.
* Short R8 names are reused between releases: a fingerprint written for another build can match an unrelated
  method (e.g. 13.4.4's `zz6.n5` also exists in 13.4.3). Patches that choose between several builds must
  check the method body (see Anti-disappearing media).
* Morphe Settings and the Plus/Web variants are not covered.
