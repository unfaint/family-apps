# Family Apps

Public releases of our family's Android apps. This repo holds no source code, only signed APKs attached to GitHub Releases. Phones install and update them with [Obtainium](https://github.com/ImranR98/Obtainium).

## Install an app on a phone

1. Install Obtainium from its [GitHub releases](https://github.com/ImranR98/Obtainium/releases) or from F-Droid.
2. When asked, allow Obtainium to **install unknown apps**.
3. In Obtainium tap **Add App** and paste `https://github.com/unfaint/family-apps`.
4. Open the app's **Additional options** and set **Filter release titles by regex** to the app's title prefix, e.g. `^Notefy`. Without it Obtainium mixes releases of different apps.
5. Tap **Add**, then **Install**.
6. In Obtainium settings, turn on background update checks. On Android 12+ updates then install without a prompt. Otherwise each update is one tap.

If the phone has a debug build of the app (from Android Studio), uninstall it first: it is signed with a different key, so the release can't install over it.

## Apps

| App | Release title prefix | Tag format | Source |
|---|---|---|---|
| Notefy | `Notefy` | `notefy-vX.Y.Z` | `unfaint/notefy` (private) |

## How releases get here

Each app's own repo publishes into this one from GitHub Actions:

1. Push a tag like `v1.2.0` in the app repo.
2. The workflow builds a signed release APK, with `versionName` taken from the tag and `versionCode` from the CI run number so it always increases.
3. It creates a release here titled `Notefy 1.2.0`, tagged `notefy-v1.2.0`, with `notefy-1.2.0.apk` attached.
4. Obtainium sees the new release and updates the phones.

## Setting up a new app

### In the app's repo

1. **Create a keystore for this app.** Use one per app, with its own file name and alias. Keep it forever (an update signed with a different key can't install over the old one, so the app would have to be uninstalled and its data lost). Back it up with its passwords in a password manager, and never commit it. See [Creating a keystore](#creating-a-keystore) for the options.
2. **Add the secrets to a GitHub environment** (Settings → Environments → New environment, named `main`; add them under that environment's *Environment secrets*):
   - `KEYSTORE_BASE64`: `base64 -w0 myapp-release.jks` (macOS: `base64 -i myapp-release.jks`)
   - `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`
   - `FAMILY_APPS_TOKEN`: a fine-grained personal access token limited to this repo with **Contents: Read and write**. The same token can be reused in every app repo.
3. **Configure Gradle signing.** In `app/build.gradle.kts`, read `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` from environment variables for the release build, and `VERSION_CODE` and `VERSION_NAME` for the version. Leave release builds unsigned when `KEYSTORE_FILE` is unset. Copy it from Notefy.
4. **Copy the workflow.** Copy `.github/workflows/release.yml` from the Notefy repo and change the app name in the tag, release title and APK file name. Keep the `environment: main` line on the job, or the secrets won't be readable. If you restrict the environment's deployment branches or tags, allow `v*` tags, because releases run on tag pushes.
5. **Keep the `applicationId` stable.** Changing it later installs a separate app and leaves the old data behind.

### In this repo

Add a row to the Apps table above.

## Creating a keystore

Pick one option. Replace `myapp` with the app's name. Whichever you use, note the file path, the keystore password, the alias and the key password: they become the `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` secrets.

### Option 1: `keytool` (needs a JDK)

```bash
keytool -genkeypair -v -keystore myapp-release.jks -alias myapp \
  -keyalg RSA -keysize 4096 -validity 36500
```

It prompts for a password, your name and organization (anything is fine) and a key password (Enter reuses the keystore password).

If you get "unable to locate a Java Runtime" you don't need to install Java separately: Android Studio bundles one.

- macOS: `"/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"`
- Windows: `"C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe"`

Use that path in place of `keytool` in the command above. Or install a JDK (for example `brew install openjdk` on macOS).

### Option 2: Android Studio UI

Build → Generate Signed App Bundle / APK → APK → Create new… Fill in the form and note the path, passwords and alias. You can cancel the wizard afterwards: the keystore file is already created.

### Option 3: `openssl` (no Java)

This makes a PKCS12 keystore, which Android tooling and the CI workflow accept as well as a `.jks`:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem \
  -days 36500 -nodes -subj "/CN=myapp"
openssl pkcs12 -export -inkey key.pem -in cert.pem \
  -name myapp -out myapp-release.p12
rm key.pem cert.pem
```

The export password you enter is used as both `KEYSTORE_PASSWORD` and `KEY_PASSWORD`, and the alias is the `-name` value. This option has not been tested end to end: if a build rejects the keystore, use Option 1 or 2.

### After creating it

- Encode it for GitHub: `base64 -w0 myapp-release.jks` (macOS: `base64 -i myapp-release.jks`) and store the output as `KEYSTORE_BASE64`.
- Back up the file and its passwords before doing anything else.

## Releasing

In the app's repo:

```bash
git tag v1.2.0 && git push origin v1.2.0
```

Check the Actions tab if the release doesn't show up here after a few minutes.

## Troubleshooting

- **"App not installed" / update refused**: the installed copy was signed with a different key (often a debug build). Uninstall it and install again.
- **Obtainium offers no update**: the new `versionCode` must be higher than the installed one. It comes from the CI run number, so it only fails if you reran an old workflow.
- **Wrong app's release shows up**: set the release title regex for that app in Obtainium.
- **Workflow can't publish**: `FAMILY_APPS_TOKEN` is missing or expired, or it lacks Contents: Read and write on this repo.
