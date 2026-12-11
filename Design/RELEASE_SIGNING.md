# Release signing

The upload key is the single piece of this project that cannot be recreated. **If it is lost, the app can never be
updated again** — a new key means a new listing, with no installs, ratings or reviews carried over. Back it up
somewhere that survives this laptop.

## 1. Create the keystore (you, once)

Pick a strong password and store it in a password manager. Do not send it to me, and do not put it in the repo.

```bash
keytool -genkeypair -v -keystore ~/relay-upload.keystore -alias relay-upload -keyalg RSA -keysize 2048 -validity 10000
```

`-validity 10000` is about 27 years; Google requires the key to outlast the app. `keytool` ships with the JDK that
Unity installs, at `/Applications/Unity/Hub/Editor/6000.0.84f1/PlaybackEngines/AndroidPlayer/OpenJDK/bin/keytool`
if it is not already on your PATH.

Back up `~/relay-upload.keystore` and the password. Two places, at least one off this machine.

## 2. Build a signed bundle

The build reads the keystore from the environment, so the password never touches a file in the project:

```bash
export RELAY_KEYSTORE=~/relay-upload.keystore
export RELAY_KEYSTORE_PASS='...'
export RELAY_KEY_ALIAS=relay-upload
export RELAY_KEY_PASS='...'
/Applications/Unity/Hub/Editor/6000.0.84f1/Unity.app/Contents/MacOS/Unity -batchmode -quit \
  -projectPath "$PWD" -executeMethod Relay.Editor.AndroidBuild.BuildReleaseAabFromCommandLine \
  -logFile /tmp/relay_aab.log
```

The result is `Builds/Android/Relay.aab`. If any of the four variables is missing the build still succeeds, but it is
signed with Android's debug key and the log says so — Play will reject that upload.

Prefer a shell that does not persist history for the export lines, or read them from your password manager's CLI.

## 3. Verify before uploading

```bash
~/Library/Android/sdk/build-tools/36.0.0/apksigner verify --print-certs Builds/Android/Relay.apk
```

It must **not** say `CN=Android Debug`. (For an `.aab`, check with `jarsigner -verify -verbose Builds/Android/Relay.aab`.)

## Play App Signing

Google re-signs your app with a key it holds; what you create above is the *upload* key, which proves the upload is
from you. If the upload key is ever compromised, Google can reset it — but only if Play App Signing is enabled when
you first publish. Enable it.
