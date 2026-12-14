# 07 Build and Release

## Build variants

| Variant | Task | Signed with | Size (no audio) | Use |
|---|---|---|---|---|
| `debug` | `:app:assembleDebug` | sideload key | ~14 MB | day-to-day, installable |
| `release` | `:app:assembleRelease` | sideload key | ~11 MB | what CI publishes |

`isMinifyEnabled` is **off** in release, deliberately: R8 rules are the owner's decision,
and a stripped build you have not tested is worse than a larger one.

Both variants are signed with the same key, so a release APK installs over a debug APK
of the same `applicationId`, and vice versa.

## Signing

### The sideload key

`app/hc-sideload.jks` is committed, with the passwords written into
`app/build.gradle.kts`:

| | |
|---|---|
| Store file | `app/hc-sideload.jks` |
| Alias | `hc` |
| Store password | `hcodia` |
| Key password | `hcodia` |
| Certificate | `CN=Hanuman Chalisa Odia, O=Sideload, C=IN` |
| SHA-256 | `BA:7C:80:C3:82:97:39:C9:4A:DB:7F:D0:03:E0:3C:C2:CE:2F:94:BE:D3:47:2E:E6:B0:CE:55:89:8F:59:24:D9` |

**Why a committed key.** Android refuses to install an update whose signing certificate
differs from the installed app's. Debug builds are signed with a machine-specific
throwaway key, so every rebuild produced "app not installed" over the previous copy. A
fixed key fixes that permanently: every build from this repository installs over the
last one.

**What it is not.** A public key with a published password is not a secret, so:

- it is fine for sideloading and for GitHub Releases,
- it is **not** acceptable for Google Play — anyone could sign an update,
- if you ever publish, generate your own upload key and never commit it.

### Switching to your own key

```kotlin
signingConfigs {
    create("release") {
        storeFile = file(System.getenv("KEYSTORE_PATH") ?: "keystore.jks")
        storePassword = System.getenv("KEYSTORE_PASSWORD")
        keyAlias = System.getenv("KEY_ALIAS")
        keyPassword = System.getenv("KEY_PASSWORD")
    }
}
buildTypes { getByName("release") { signingConfig = signingConfigs.getByName("release") } }
```

and pass the values as repository secrets in CI. Changing the key means users must
uninstall the sideload-signed app once.

## Versioning

`versionCode` and `versionName` live in `app/build.gradle.kts`:

```kotlin
versionCode = 4
versionName = "1.2.0"
```

`versionCode` must increase for every release; Android refuses to install an APK with a
lower or equal code over an existing install. Bump both, commit, tag, push.

## The release workflow

`.github/workflows/release.yml`, triggered by a `v*` tag or manual dispatch.

```
checkout → JDK 17 → Android SDK → (optional) fetch recording
         → ./gradlew :app:assembleRelease
         → rename to hanuman-chalisa-odia-<version>.apk, sha256sum
         → publish a GitHub Release with the APK and the .sha256
```

Notes on each step:

- **`android-actions/setup-android`** installs the command-line tools and accepts
  licences; AGP then downloads `platforms;android-37.2` and the build tools itself on
  the first build.
- **The recording is opt-in.** It is fetched only when the manual dispatch input
  `bundle_audio` is checked, or when the repository variable `BUNDLE_AUDIO` is `true`.
  Default: no recording, because it is a commercial release with no licence attached.
  To enable it for every tag build: *Settings → Secrets and variables → Actions →
  Variables → New repository variable*, name `BUNDLE_AUDIO`, value `true`.
- **The release body** carries the version, the minimum Android version, the SHA-256 of
  the APK, and a plain statement that the recording is not included.

### Cutting a release

```bash
# 1. bump the version in app/build.gradle.kts
# 2. commit
git commit -am "release: v1.2.1"
git push

# 3. tag and push the tag — this starts the workflow
git tag v1.2.1
git push origin v1.2.1
```

The run appears under *Actions*, and the release under *Releases*.

### Manual dispatch

*Actions → Release → Run workflow*, give it a tag (e.g. `v1.2.1`) and optionally tick
`bundle_audio`. Useful for re-cutting a release without touching the tag.

### Verifying a download

```bash
sha256sum hanuman-chalisa-odia-1.2.0.apk
# compare with the value in the release body / the .sha256 asset
```

A truncated download is the most common cause of "there was a problem parsing the
package"; the checksum settles it in one command.

## Building in constrained environments

The Android toolchain is memory hungry. If Gradle dies with
`Native memory allocation (mmap) failed` or `Map failed`:

```bash
gradle :app:assembleDebug --no-daemon \
  -Dorg.gradle.jvmargs="-Xmx1100m -XX:CompressedClassSpaceSize=64m \
    -XX:MaxMetaspaceSize=384m -XX:+UseSerialGC -XX:ActiveProcessorCount=2" \
  -Pkotlin.compiler.execution.strategy=in-process
```

and raise the address-space limit if your shell caps it (`ulimit -v unlimited`). The
`CompressedClassSpaceSize` flag matters: without it the JVM reserves 1 GB of class space
up front and fails on a small machine.

## Checks before you publish

- [ ] `versionCode` increased
- [ ] Odia text reviewed by someone who reads Odia
- [ ] `./gradlew :app:assembleRelease` builds clean
- [ ] the APK installs over the previous version (same key, higher versionCode)
- [ ] no INTERNET permission in the merged manifest
- [ ] you have the right to include the recording, or the build omits it
