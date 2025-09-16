macOS applies a "quarantine" flag to applications downloaded from the internet.
Because SpeedPing is not code-signed with an Apple Developer certificate, macOS will block it from launching with a warning like:

> “SpeedPing.app” cannot be opened because the developer cannot be verified.

✅ Why this is safe:

* This app is self-contained, does not install anything system-wide.
* You can inspect the source code or build it yourself.
* Removing the quarantine flag simply tells macOS “I trust this app.”

🛠 How to Remove the Quarantine Flag

* Open Terminal
* Run the following command:
```
xattr -r -d com.apple.quarantine SpeedPing.app
```