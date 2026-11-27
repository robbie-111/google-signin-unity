# Changelog

All notable changes to this package are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Breaking — the External Dependency Manager dependency changed from Google's EDM4U (`com.google.external-dependency-manager` 1.2.187, via OpenUPM) to Unity's `com.unity.external-dependency-manager` 2.1.1 (Unity Registry), and the minimum Unity version rose from 2021.3 to 2022.3.** The OpenUPM scoped registry is no longer needed; remove it from `manifest.json`. Projects that already have EDM4U installed (as a package or under `Assets/ExternalDependencyManager`) must remove it, because only one EDM may be installed.
- **Breaking — `SignInLegacy()`, `SignInLegacyAsync()` and `SignInLegacyFuture()` were removed; use `SignIn()`, `SignInAsync()` and `SignInFuture()`.** On Android the UI is now chosen by the new `GoogleSignInConfiguration.AndroidSignInStyle`: `Popup` (default, the former `SignInLegacy()` "Sign in with Google" dialog, `GetSignInWithGoogleOption`) or `BottomSheet` (the former `SignIn()` bottom sheet, `GetGoogleIdOption`). Existing `SignIn()` callers switch from the bottom sheet to the popup without a compile error; set `AndroidSignInStyle = AndroidSignInStyle.BottomSheet` to keep the old behavior. iOS, Editor and desktop behavior is unchanged.
- Android `HidePopups` now applies only to `BottomSheet`. It no longer sets `preferImmediatelyAvailableCredentials` for the popup flow, where it could make the request fail instead of showing the dialog.
- **Breaking — iOS client ID has a single source.** The reversed client ID URL scheme in Player Settings (`com.googleusercontent.apps.*`) is written to Info.plist as `GIDClientID` by `GoogleSignInPostBuildProcessor`, and the runtime configures `GIDSignIn` only from it, with `WebClientId` as the server client ID. Project `.plist` assets (`CLIENT_ID`, `REVERSED_CLIENT_ID`, `WEB_CLIENT_ID`) are no longer read; add the URL scheme instead.
- Editor/desktop ignores `RequestAuthCode` with a warning instead of failing with `DEVELOPER_ERROR`, so configurations shared with mobile builds keep working.
- iOS GoogleSignIn updated from 9.0.0 to 10.1.0, declared both as a Swift package (`replacesPod="GoogleSignIn"`) and as a CocoaPod. 10.1.0 is the last GoogleSignIn release published to CocoaPods.

### Removed

- **Breaking — `GoogleSignInConfiguration.ClientSecret` was removed.** Editor/desktop GIS sign-in does not use a client secret. Remove any `ClientSecret` assignments from consumer code. The obsolete serialized sample-scene field was also removed.
- **Breaking — `GoogleSignInConfiguration.UseGameSignIn`, `RequestIdToken` and `RequestProfile`.** They had no effect on Android and iOS and only worked in Editor/desktop. The ID token and profile fields (`DisplayName`, `GivenName`, `FamilyName`, `ImageUrl`) are now always returned on every platform; delete these assignments from your configuration. The matching parameters were removed from the Java and iOS native `configure` entry points.
- Android `GoogleSignInHelper.signInLegacy()` and iOS `GoogleSignIn_SignInLegacy` native entry points.
- `Editor/iOS/PListProcessor.cs` and `Editor/iOS/PListImporter.cs`. `PostBuildProcessor.cs` (`GameBuilder`) became `GoogleSignInPostBuildProcessor.cs`.

### Fixed

- Android no longer passes `AccountName` as an ID-token nonce. Account-name hints are unsupported by the current Android request API and are ignored.
- Android `SignInListener` callbacks are marked `[Preserve]`, so IL2CPP stripping cannot remove the methods Java invokes by name.
- iOS clears an existing account hint when configured with a null or empty `AccountName`.
- iOS no longer crashes when no client ID is configured; `SignIn()` reports `DEVELOPER_ERROR` if `GIDClientID` is missing.
- Updated `HidePopups` documentation to describe its Android Credential Manager behavior rather than the obsolete Games popup behavior.

### Added

- `GoogleSignInConfiguration.AndroidSignInStyle` (see Changed).
- Editor/desktop GIS sign-in now passes an optional `AccountName` as `login_hint`. No hint is sent for an unset value.

## [1.0.0]

First release under the new package id and repository layout.

### Changed

- **Breaking — package renamed** from `com.google.signin` to `com.robbie111.google-signin`. Consumers must remove the old entry from `manifest.json` and add the new one.
- **Breaking — assembly renamed** from `GoogleSignin` to `Robbie111.GoogleSignIn`. Any `.asmdef` referencing this package needs updating. The C# namespace `Google` and the public API are unchanged, so calling code does not change.
- **Breaking — install URL now requires `?path=`**, because the package moved from the repository root into `Packages/com.robbie111.google-signin/`.
- The package now follows the standard UPM layout: runtime code under `Runtime/`, editor code under `Editor/`.
- Editor code moved into its own assembly (`Robbie111.GoogleSignIn.Editor`, Editor platform only) instead of being compiled into the runtime assembly behind `#if UNITY_EDITOR` guards.

- **Breaking — the sign-in entry points were renamed.** `SignIn()` became `SignInLegacy()` and `SignInSilently()` became `SignIn()`, along with their `Async`/`Future` variants. `SignInSilently` was a misnomer: on Android it maps to `GetGoogleIdOption`, which still shows UI unless `HidePopups` is set. **Existing calls to `SignIn()` keep compiling but change behaviour** — they now take the prefer-existing-account path instead of always showing the picker. Rename them to `SignInLegacy()` to keep the old behaviour.
- Android `getStatus()` now classifies credential exceptions instead of reporting everything as `INTERNAL_ERROR`. A dismissed account picker raises `GetCredentialCancellationException`, which CredentialManager reports as an exception rather than a cancelled task; it now maps to `CANCELED`, so `Task.IsCanceled` finally fires on Android. `NoCredentialException` maps to `DEVELOPER_ERROR`.

### Removed

- **The `System.Web` dependency and the `csc.rsp` that pulled it in.** The single use of `HttpUtility.ParseQueryString` in the Editor/Standalone OAuth flow was replaced with a local query-string parser. Consumers no longer have to set Api Compatibility Level to `.NET Framework`; the package builds under the default `.NET Standard 2.1`.
- `google-signin-plugin_v1.0.4.txt`, a dead External Dependency Manager VersionHandler manifest listing pre-UPM asset paths that no longer exist.

### Added

- `SampleProject/`, a Unity project wired to the package through a relative `file:` dependency, giving the repository its first way to verify a change compiles. The sample now lives there too (`Assets/SignInSample/`), so the sample script is compiled for the first time instead of sitting uncompiled in `Samples~`.
### Changed

- **The sample was replaced.** The old Unity 5.6.1f1 binary scene and `SigninSampleScript.cs` are gone; the sample is now `Scenes/SampleScene.unity` + `Scripts/GoogleSignInSample.cs`, carrying buttons for interactive sign-in, silent sign-in, games sign-in, sign-out and disconnect. The scene is YAML text, so it is diffable in review.
