# Forked to upgrade base library to newer version

https://developer.android.com/identity/sign-in/legacy-gsi-migration
https://developers.google.com/identity/sign-in/ios/quick-migration-guide

Thank for ios fix which was cherrypicked from this fork : https://github.com/pillsgood/google-signin-unity which came from @DulgiKim https://github.com/googlesamples/google-signin-unity/pull/205#issuecomment-1724733615

Android was migrated to use `CredentialManager` and `AuthorizationClient` since [GoogleSignInAccount was deprecated](https://developers.google.com/android/reference/com/google/android/gms/auth/api/signin/GoogleSignInAccount)

However, `GoogleIdTokenCredential` actually not provide numeric unique ID anymore and set email as userId instead, so I have to extract jwt `sub` value from idToken (which seem like the same id as userId from GoogleSignIn of other platform)

Also, this new system seem like it did not support email hint. And now require WebClientId in addition to Android Client ID. Which need to provided at configuration initialization

```C#
        GoogleSignIn.Configuration = new GoogleSignInConfiguration() {
            RequestEmail = true,
            RequestAuthCode = false, // ignored with a warning on Editor/desktop
            AndroidSignInStyle = AndroidSignInStyle.Popup, // or BottomSheet; Android only
            // must be web client ID, not android client ID
            WebClientId = "XXXXXXXXX-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com",
#if UNITY_EDITOR || UNITY_STANDALONE
            DesktopLoginPort = 49215 // optional; this is the default
#endif
        };
```

Requires Unity 2022.3 or newer. The sample project uses 6000.3.18f1.

## Sign-in behavior

This package supports explicit sign-in requests only, through a single
`SignIn()` entry point (plus its `SignInAsync()` and `SignInFuture()` variants).
There is no silent or cache-only login API. The ID token and the profile fields
(`DisplayName`, `GivenName`, `FamilyName`, `ImageUrl`) are always returned;
`Email` requires `RequestEmail = true`.

| Platform | `SignIn()` |
|---|---|
| Android | Credential Manager UI chosen by `AndroidSignInStyle`: `Popup` (default, `GetSignInWithGoogleOption`) or `BottomSheet` (`GetGoogleIdOption`) |
| iOS | `signInWithPresentingViewController` |
| Editor / desktop | Interactive localhost GIS page |

`AndroidSignInStyle` is read once, when `DefaultInstance` is created.

## Editor / desktop sign-in

Editor and Windows/macOS/Linux standalone players use Google Identity Services (GIS)
in the system browser. Set `WebClientId` to an OAuth client of type **Web application**
A client secret is not required.

In Google Cloud Console, add both entries to **Authorized JavaScript origins**:

```text
http://localhost
http://localhost:49215
```

No **Authorized redirect URI** is required for this implementation: the GIS button
uses popup mode and a JavaScript callback, then posts the returned `credential` to
the local Unity listener. If you change `DesktopLoginPort`, register the matching
origin as well. The port is fixed per configuration; if another process occupies
it, sign-in reports `DEVELOPER_ERROR` instead of choosing an unregistered port.

`SignIn()` opens a local page with the official Google sign-in button and a
cancel button. Click the Google button, choose an account, then return to Unity
when the page reports success. The listener accepts one sign-in at a time, closes
after completion, and times out after 120 seconds if no result arrives. Closing
the browser tab alone may therefore finish as `TIMEOUT`; the page's cancel button
or `SignOut()` completes the pending request as `CANCELED`.

The result contains `IdToken`, `UserId` and the profile fields from the JWT
claims; `Email` only when `RequestEmail` is true. No token-exchange or user-info
API call is made. This flow does not return authorization codes or access/refresh
tokens, so `RequestAuthCode = true` is ignored with a warning and `AuthCode` stays
null. Additional Google API scopes are not requested.

No cached token is reused; each call starts an explicit browser login. `ForceTokenRefresh` is retained for compatibility but has no effect on
Editor/desktop. `SignOut()` cancels a pending request and releases its listener.
It does not sign the browser out of Google. `Disconnect()` is not implemented
for this desktop flow.

The localhost response is bound to its request using a random session path, origin
and nonce checks. JWT issuer, audience and expiry are checked for response matching,
**not cryptographic signature verification**. Send the original ID
token to your backend, and verify Google's signature and token claims there before
trusting the identity. Do not log the token.

References: [GIS setup](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid),
[JavaScript API](https://developers.google.com/identity/gsi/web/reference/js-reference),
[server-side ID-token verification](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token).

### Account hints and Android selection options

| Option | Android | iOS | Editor / desktop |
|---|---|---|---|
| `AccountName` | Unsupported; ignored | Optional user ID/email `hint` | Optional GIS `login_hint` |
| `AndroidSignInStyle` | `Popup` (default) or `BottomSheet` | Ignored | Ignored |
| `HidePopups` | `BottomSheet` only, described below | Ignored | Ignored |

`AccountName` is a hint, not a restriction to a specific account. Null or empty
means no hint; setting it to either clears the previous hint during iOS
configuration. Account names are never passed as ID-token nonces.

On Android with `AndroidSignInStyle.BottomSheet`, `HidePopups = true` sets
`preferImmediatelyAvailableCredentials`, `filterByAuthorizedAccounts` and
`autoSelectEnabled` to true, so only previously authorized accounts are eligible
and automatic selection may occur. It does not guarantee that all UI is hidden.
With `Popup` it is ignored, because preferring immediately available credentials
could make the request fail instead of showing the dialog. The default is false.

## Installation

The package lives in a subfolder of its repository, so the `?path=` query is required:

```json
{
  "dependencies": {
    "com.robbie111.google-signin": "https://github.com/robbie-111/google-signin-unity.git?path=Packages/com.robbie111.google-signin"
  }
}
```

`com.unity.external-dependency-manager` (Unity's External Dependency Manager, which resolves `Editor/GoogleSignInDependencies.xml`) and `com.unity.nuget.newtonsoft-json` both resolve from Unity's registry with no extra setup. Install only one External Dependency Manager: if the project already has Google's EDM4U (`com.google.external-dependency-manager` or an `Assets/ExternalDependencyManager` copy), remove it.

Append `#v1.0.0` to the Git URL to pin a release.

## iOS setup

The iOS client ID has a single source: the reversed client ID URL scheme.
Add `com.googleusercontent.apps.{YourCloudProjectID}-yyyy…` (the
`REVERSED_CLIENT_ID` of your iOS OAuth client) under **Player Settings > iOS >
Supported URL schemes**. At build time `GoogleSignInPostBuildProcessor` reverses
it and writes `GIDClientID` into the generated Info.plist, and the runtime
configures `GIDSignIn` only from that key, so the callback scheme and the client
ID cannot disagree. Without the scheme the build logs a warning and `SignIn()`
reports `DEVELOPER_ERROR`.

The server client ID is taken from `WebClientId` at runtime; nothing needs to be
added to a plist. GoogleSignIn-iOS 10.1.0 is resolved through the External Dependency Manager, as a Swift
package when its Swift Package Manager integration is on (the default) or as a
CocoaPod otherwise.

### Document below is original README, some information might be outdated

> Treat everything below as upstream reference text. The Google Cloud Console setup and the Firebase Auth recipe are still accurate; the build and import instructions are not, and the ones that no longer apply have been removed or marked.

# Google Sign-In Unity Plugin
_Copyright (c) 2017 Google Inc. All rights reserved._


## Overview

Google Sign-In API plugin for Unity game engine.  Works with Android and iOS.
This plugin exposes the Google Sign-In API within Unity.  This is specifically
intended to be used by Unity projects that require OAuth ID tokens or server
auth codes.

It is cross-platform, supporting both Android and iOS.

See [Google Sign-In for Android](https://developers.google.com/identity/sign-in/android/start)
for more information.

## Configuring the application  on the API Console

To authenticate you need to create credentials on the API console for your
application. The steps to do this are available on
[Google Sign-In for Android](https://developers.google.com/identity/sign-in/android/start)
or as part of Firebase configuration.
In order to access ID tokens or server auth codes, you also need to configure
a web client ID.

## How to build the sample


### Get a Google Sign-In configuration file
This file contains the client-side information needed to use Google Sign-in.
The details on how to do this are documented on the [Developer website](https://developers.google.com/identity/sign-in/android/start-integrating#get-config).

Once you have the configuration file, open it in a text editor.  In the middle
of the file you should see the __oauth_client__ section:
```
      "oauth_client": [
        {
          "client_id": "411000067631-hmh4e210xxxxxxxxxx373t3icpju8ooi.apps.googleusercontent.com",
          "client_type": 3
        },
        {
          "client_id": "411000067631-udra361txxxxxxxxxx561o9u9hc0java.apps.googleusercontent.com",
          "client_type": 1,
          "android_info": {
            "package_name": "com.your.package.name.",
            "certificate_hash": "7ada045cccccccccc677a38c91474628d6c55d03"
          }
        }
      ]
```

There are 3 values you need for configuring your Unity project:
1. The __Web client ID__.  This is needed for generating a server auth code for
your backend server, or for generating an ID token.  This is the `client_id`
value for the oauth client with client_type == 3.
2. The __package_name__.  The client entry with client_type == 1 is the
Android client.  The package_name must be entered in the Unity player settings.
3.  The keystore used to sign your application. This is configured in the publishing settings of the Android Player properties in
the Unity editor.  This must be the same keystore used to generate
the SHA1 fingerprint when creating the application on the console.  __NOTE:__
The configutation file does not reference the keystore, you need to keep track of
this yourself.


### Create a new project and import the plugin
Create a new Unity project and add this package as shown in [Installation](#installation) above.
This contains native code, C# Unity code needed to call the Google Sign-In API for both Android and iOS.

### Import the sample scene
In the Package Manager window, select this package and import the **SignIn Sample**.
This is not needed if you are integrating Google Sign-In into your own application.

### Configure the web client id
1. Open the sample scene in `Assets/Samples/Google Sign-In for Unity/<version>/SignIn Sample/MainScene`.
2. Select the Canvas object in the hierarchy and enter the web client id
in the __SignInSampleScript__ component.

## Building for Android
1. Under Build Settings, select Android as the target platform.
2. Set the package name in the player settings to the package_name you found in
the configuration file.
3. Select the keystore file, the key alias, and passwords.
4. Resolve the Google Play Services SDK dependencies by selecting from the menu:
    __Assets/Play Services Resolver/Android Resolver/Resolve__.  This will add
    the required .aar files to your project in `Assets/Plugins/Android`.

## Building for iOS
For iOS, follow the instructions for creating a GoogleService-Info.plist file on
https://developers.google.com/identity/sign-in/ios/start-integrating.

In Unity, after switching to the iOS player, make sure to run the Play Services
Resolver.  This will add the required frameworks and libraries to the XCode
project via CocoPods.

After generating the XCode project from Unity, download the GoogleService-Info.plist file
from the Google Developers website and add it to your XCode project.

## Using the Games Profile to sign in on Android
To use the Play Games Services Gamer profile when signing in, you need to edit the
dependencies in `Assets/GoogleSignIn/Editor/GoogleSignInDependencies.xml`.

> **Outdated.** The `play-services-games` dependency was removed from `Editor/GoogleSignInDependencies.xml` during the CredentialManager migration, so there is nothing to uncomment. Games-profile sign-in is not currently wired up.


## Using this plugin with Firebase Auth
Follow the instructions to use Firebase Auth with Credentials on the [Firebase developer website]( https://firebase.google.com/docs/unity/setup).

Make sure to copy the google-services.json and/or GoogleService-Info.plist to your Unity project.

Then to use Google SignIn with Firebase Auth, you need to request an ID token when authenticating.
The steps are:
1. Set the web client id as described above (the ID token is always returned).
2. Call __SignIn()__.
3. When handling the response, use the ID token to create a Firebase Credential.
4. Call Firebase Auth method  __SignInWithCredential()__.

```
    GoogleSignIn.Configuration = new GoogleSignInConfiguration {
      // Copy this value from the google-service.json file.
      // oauth_client with type == 3
      WebClientId = "1072123000000-iacvb7489h55760s3o2nf1xxxxxxxx.apps.googleusercontent.com"
    };

    Task<GoogleSignInUser> signIn = GoogleSignIn.DefaultInstance.SignIn ();

    TaskCompletionSource<FirebaseUser> signInCompleted = new TaskCompletionSource<FirebaseUser> ();
    signIn.ContinueWith (task => {
      if (task.IsCanceled) {
        signInCompleted.SetCanceled ();
      } else if (task.IsFaulted) {
        signInCompleted.SetException (task.Exception);
      } else {

        Credential credential = Firebase.Auth.GoogleAuthProvider.GetCredential (((Task<GoogleSignInUser>)task).Result.IdToken, null);
        auth.SignInWithCredentialAsync (credential).ContinueWith (authTask => {
          if (authTask.IsCanceled) {
            signInCompleted.SetCanceled();
          } else if (authTask.IsFaulted) {
            signInCompleted.SetException(authTask.Exception);
          } else {
            signInCompleted.SetResult(((Task<FirebaseUser>)authTask).Result);
          }
        });
      }
    });
```


## Questions? Problems?
Post questions to this [Github project](https://github.com/googlesamples/google-signin-unity).
