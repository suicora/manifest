# Suicora manifest

Local manifest for the Suicora ROM (clean AOSP `android-17.0.0_r1` on POCO F5 marble, stock HyperOS vendor).

```
repo init -u https://android.googlesource.com/platform/manifest -b android-17.0.0_r1 --depth=1 --no-clone-bundle
mkdir -p .repo/local_manifests && curl -L https://raw.githubusercontent.com/suicora/manifest/main/local_manifests/suicora.xml -o .repo/local_manifests/suicora.xml
repo sync -c --no-tags --no-clone-bundle -j16 --optimized-fetch
```

googlesource needs a git cookie (`.gitcookies` from https://android.googlesource.com/new-password).

After the sync, the steps that are not git projects (see the `suicora/suicora` repo, `BUILD.md`):
1. `device/xiaomi/marble/fetch-stock.sh`: extracts the stock vendor set from Xiaomi's OTA and verifies it against `stock-SHA256SUMS` (blobs are never published).
2. `scripts/import-miuicamera.sh`: MIUI Camera at pinned commits.
3. `analyze.sh`, then `build.sh`.

Patched projects (`suicora-17` branches) hold the base tree as one import commit plus the Suicora patch commits; the same patches are in `suicora/suicora/patches/suicora`.
