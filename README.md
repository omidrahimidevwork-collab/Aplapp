AppLab v2.6.0

Professional Android APK Analyzer & Crash Diagnostics Toolkit

AppLab is a professional Android application analysis and diagnostics tool designed to inspect APK files, identify potential security and compatibility issues, analyze crash reports, and generate detailed technical reports.

Built with native Kotlin, Jetpack Compose, and modern Android architecture.

📥 Download

Latest Release: v2.6.0

- "Download AppLab v2.6.0 APK" (https://drive.google.com/uc?id=1RSL811pCkvGMhwYkocx_AMeqxTAfwjTR&export=download)
- "Download Complete Source Code (ZIP)" (https://drive.google.com/uc?id=1VYy6s1gVzfNGI9Rhx5aJQdGn0raeGSYY&export=download)
- "View All Delivery Files on Google Drive" (https://drive.google.com/drive/folders/11svMbJkb3OE0Cu8i0UhjiJ_BfFv_p3MS)

SHA-256 Verification

File| SHA-256
APK| "986cde6c9dcefee308256fdec9ed0b65aaaee2b43e71eb85f46ea81bc2b11c37"
Source ZIP| "938c6f30992e680f01021805d318c6274f00df3d20d41981da9cf0bca76f5c5f"

🚀 Features

1. APK Analysis

- APK package information and metadata inspection.
- AndroidManifest.xml analysis.
- DEX file inspection.
- Resources.arsc analysis.
- Native library and ABI detection.
- APK archive integrity verification.
- File hashes and asset inspection.

2. Security Analysis

- Permission auditing.
- Application component inspection.
- APK signing certificate analysis.
- Signature verification.
- Potential security issue detection.
- ZIP structure and extraction risk checks.

3. Crash Finder & Diagnostics

- Crash report analysis.
- Stack trace parsing.
- ANR-related diagnostic information.
- App-owned Logcat collection.
- Historical process exit information where supported.
- Bug Report ZIP/TXT import and analysis.
- Error classification and diagnostic suggestions.

4. Log Analysis

- Application-specific log collection.
- Permission-aware Logcat access.
- Runtime error identification.
- Log filtering and analysis.
- Sensitive information redaction in reports.

Android restricts access to system-wide logs for ordinary applications. AppLab does not bypass Android security restrictions or require root access.

5. APK Validation & Comparison

- APK integrity validation.
- Version comparison.
- Package information comparison.
- Resource inspection.
- Application history and analysis records.

6. Advanced Reporting

Export analysis results in multiple formats:

- PDF
- HTML
- JSON
- TXT
- Markdown

7. User Experience

- Simple Mode for beginners.
- Expert Mode for advanced users.
- Persian and English interface.
- Right-to-left layout support.
- Modern Material 3 interface.
- Offline APK analysis.

The core analysis features work locally without requiring an internet connection.

🛠️ Technical Architecture

- Kotlin
- Jetpack Compose
- Material 3
- Clean Architecture
- MVVM
- Room Database
- DataStore
- Hilt
- Android Storage Access Framework
- FileProvider

📱 Compatibility

Property| Value
Application| AppLab
Package| "com.applab.analyzer"
Version| 2.6.0
Version Code| 10
Minimum Android| Android 6.0 (API 23)
Target SDK| API 35
Build Type| Release
Debuggable| No

🧪 Testing & Validation

- 96 automated tests passed.
- Five test modules.
- 15 test classes.
- APK signature verification completed.
- APK archive integrity verified.
- Release package validation completed.

Testing limitations: Physical-device runtime testing was not completed. Robolectric runtime tests covered API 23–34; API 35 was compile/target validated but not physically runtime-tested. Real-world Android 13–15 permission behavior and device-specific functionality still require device testing.

R8 minification was not enabled in this release.

🔐 Privacy & Security

- Core APK analysis runs locally.
- No root access required.
- No Android security restriction bypass.
- Sensitive information is redacted in generated reports.
- Log access depends on Android permissions and platform restrictions.

👨‍💻 Developer

aMiR tataloo

Support: "@relaxeis" (https://t.me/relaxeis)

📄 License

License and redistribution terms should be specified by the repository owner before public redistribution.

---

AppLab v2.6.0 — Android APK Analysis & Diagnostics.

Built in 3 days.
