# Moonlight Custom Theme

Installers for the custom Android and Windows builds of Moonlight.

## Android

In Obtainium, open **Add App** and enter:

```text
https://github.com/the0neand0nly001/Moonlight-Custom-Theme
```

Obtainium tracks the signed APK for the Galaxy S24 and compatible ARM64 devices. If you already have the custom build installed, install over it to keep your pairings. The Android package is `com.limelight.unofficial` and installs separately from the Play Store edition.

Set **Filter Release Titles by Regular Expression** to `^Android ` (including the trailing space) and leave **Verify Latest Tag** off. This lets Obtainium find the latest Android release when a Windows-only release is newer.

The expected SHA-256 signing certificate is `39b79989a151345892c60422644f5502be014ce2407a2aebd5faab2abc7163fe`. You can add it under the app's expected signing certificate hashes in Obtainium.

## Windows

Download and run `Moonlight-Custom-Setup-x64.exe` from [the latest release](https://github.com/the0neand0nly001/Moonlight-Custom-Theme/releases/latest) on Windows 11 x64. To get release notifications, select **Watch → Custom → Releases** on GitHub. Run the new installer when the Windows version changes.

## Publishing updates

Create a new release with a new tag. When Android changes, start the release title with `Android ` and use the Android version as the tag, for example `12.2-moon.5`. For a Windows-only update, start the title with `Windows ` and use a tag such as `windows-6.2.0.2`. List the versions included in the release notes.

- Attach one installable Android APK named `Moonlight-Custom-Android-arm64.apk`. Keep the same Android package and release signing key and increment `versionCode` for each Android update.
- Attach `Moonlight-Custom-Setup-x64.exe`. Increase the installer version when rebuilding Windows.
- Include the current Windows installer in each Android release so the latest release always has a Windows download. Windows-only releases can omit the Android APK.
- Attach the matching source archives and SHA-256 checksums. Check the draft assets before publishing. See the [GitHub Releases guide](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).

Based on [Moonlight Android](https://github.com/moonlight-stream/moonlight-android) and [Moonlight Qt](https://github.com/moonlight-stream/moonlight-qt).
