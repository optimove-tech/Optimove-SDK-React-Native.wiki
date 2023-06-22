Deep linking allows users to reach app content by clicking a link. This can be achieved even if the app is not installed.

## Setup in Mobile Marketing UI

Select your app, expand 'Deferred Deep Linking', then click 'Configuration' to start.

Enter the subdomain (of the lnk.click domain) that you want to use for your Deferred Deep Links.

To use Deferred Deep Links with your Android app, toggle the switch next to Android Config on. Enter the URL to your app in the Play Store, the Package for your app and the colon separated, SHA256 signing certificate fingerprint(s).

> Note that if you are publishing to Google Play and app signing by Google Play is enabled, you need to add two SHA256 fingerprints: one obtained from signing APK locally and one obtained from Google Play console. Fingerprints are necessary for deep linking into your app without showing a disambiguation dialog.

## ************** Android **************

Make sure that the initialization builder method ```deeplinkEnabled``` is called with ```true```:

```Java
OptimoveReactNativeInitializer.initializeOptimove(
    OptimoveReactNativeConfig.newInstance()
                                .optimoveCredentials("<YOUR OPTIMOVE CREDENTIALS>")
                                .optimobileCredentials("<YOUR OPTIMOBILE CREDENTIALS>")
                                .deeplinkEnabled(true)
                                //...
                                .build(), getApplicationContext());
```

Add an intent filter to your main activity:

```xml
<intent-filter android:label="deepLabel" android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <!-- Specify which URIs should be matched. Note, domain should be .lnk.click -->
    <data android:scheme="https" android:host="subdomain.lnk.click"/>
</intent-filter>
```

> Note that the subdomain you specify above should match the one you specified on the deep link configuration page on the Mobile Marketing UI.

> Note that setting `android:autoVerify="true"` will verify ownership of the domain, so, instead of offering a list of apps to select from your app will open automatically. No further actions are needed to enable this.

Add following overrides to the main activity:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    Optimove.getInstance().seeIntent(getIntent(), savedInstanceState);
}

@Override
public void onWindowFocusChanged(boolean hasFocus) {
    super.onWindowFocusChanged(hasFocus);
    Optimove.getInstance().seeInputFocus(hasFocus);
}

/*
 * If the main activity in AndroidManifest has android:launchMode="singleTop", add following lines as well.
 * It is advisable to have launch mode single top, as otherwise app link will create another copy of the
 * activity on top of the stack if activity is already running.
 */

//@Override
//protected void onNewIntent(Intent intent) {
//    super.onNewIntent(intent);
//    Optimove.getInstance().seeIntent(intent);
//}
```

## ************** iOS **************

Make sure that the initialization ```enableDeferredDeepLinking``` param is ```true```:

```swift
//
OptimoveInitializer.initialize("<YOUR OPTIMOVE CREDENTIALS>", optimobileCredentials: "<YOUR OPTIMOBILE CREDENTIALS>", inAppConsentStrategy: "auto-enroll|in-app-disabled|explicit-by-user", enableDeferredDeepLinking: true)
```

Associate a domain with your app. Note that the subdomain you specify here should match the one you specified on the deep link configuration page in the Mobile Marketing UI.

Add the `Associated Domains` capability to your main app target. Set 'domains' to `applinks:{yourSubdomain}.lnk.click`

Add the following to the AppDelegate:

### Objective C
```objc
- (BOOL)application:(UIApplication *)application continueUserActivity:(NSUserActivity *)userActivity restorationHandler:(void (^)(NSArray<id<UIUserActivityRestoring>> *restorableObjects))restorationHandler {
    return [OptimoveInitializer application:application userActivity:userActivity restorationHandler:restorationHandler];
}
```

## ************** Typescript / Javascript **************

Finally, configure a deep link handler:

```ts
Optimove.setDeepLinkHandler((deepLink) => {
   
});
```


