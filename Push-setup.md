# Configuration

Optimove SDK provides all functionality to handle push registration & notifications using FCM and APNS.

## Android

To integrate into your Android project, you have to complete the following steps:

### Set up a Firebase Project & enable FCM

Set up an [FCM project](https://firebase.google.com/docs/cloud-messaging/) and configure push for your app.

Optimove requires a service account to execute campaigns for your FCM project. This service account should contain a custom role with just one permission - `cloudmessaging.messages.create` (you can read about custom roles [here](https://cloud.google.com/iam/docs/understanding-custom-roles), about this specific permission [here](https://firebase.google.com/docs/projects/iam/permissions#messaging))

Follow these steps to generate this key:

1. Go to your Google Cloud Platform console
2. Navigate to IAM  & Admin
3. Navigate to Roles
4. Click on "Create Role" at the top
5. Fill the fields (As a name you can choose something like 'Optimove FCM')
6. Click on "Add Permissions"
7. Search for `cloudmessaging.messages.create` and choose it
8. Click create
9. Navigate to Service Accounts
10. Click on "Create Service Account" at the top
11. Select the custom role you created in 8
12. Click done
13. Click on the service account you generated
14. Generate a key to this service account

If you have multiple App projects (for example, one for production and one for staging), you must perform this step for each project.

> Please note it is the Google Service Account private key JSON file that needs to be uploaded to your mobile UI, not the Google Services JSON file you include in your app project.

## Configure Mobile Push Channel

Access your Optimove dashboard and select 'Settings' then under the 'OptiMobile' section, select 'Mobile Push Config' 

Click the cog icon in the row for Android and in the popup when prompted enter the credentials for FCM.

### Integrate SDK components with your Android project

To begin, ensure you have [added the Firebase components](https://firebase.google.com/docs/android/setup) to your app as shown below.
Also, make sure you have the `google-services.json` file from your Firebase app 'General' settings, in your `app/` folder.

In the **root** `build.gradle`, ensure the Google repository is enabled and the google-services plugin is on the classpath:

```groovy
buildscript {
    // ...
    dependencies {
        // ...
        classpath 'com.google.gms:google-services:4.3.10' // google-services plugin
    }
}

allprojects {
    // ...
    repositories {
        google() // Google's Maven repository
        // ...
    }
}
```

Next, in your **app** module's `build.gradle` add FCM dependency and apply the google-services plugin. Optimove supports [19.0.0, 22.99.99] Firebase Messaging version range, which corresponds to [20.0.0, 28.99.99] Bill of Materials version range.

```groovy
apply plugin: 'com.android.application'

dependencies {
    ...
    implementation platform('com.google.firebase:firebase-bom:28.2.0')
    implementation 'com.google.firebase:firebase-messaging'
}

// ADD THIS AT THE BOTTOM
apply plugin: 'com.google.gms.google-services'
```
## iOS

To integrate into your iOS project, you have to complete the following steps:

### Generate credentials

In order to generate a P8 key for Apple services first access your account at `https://developer.apple.com/` and select 'Certificates, Identifiers & Profiles', then select 'Keys' on the left.

![Apple Developer - Keys](images/apple-keys.png)

Select 'Create a Key' and on the form 'Register a New Key' enter a meaningful name such as 'APNS Access Key' and check the 'Enable' checkbox for 'Apple Push Notifications service (APNs)', click 'Continue'.

![Apple Developer - Register Key](images/register-key.png)

On the confirmation screen double check the APNs enablement is set then click 'Register'

On the final screen take note of your KeyID and download the key. Note that you can only download the key once, if lost the key must be revoked and re-created.

Downloading the key will save a `.p8` file with the access credentials.

You now have all the details to configure your Mobile push channel. Access your Optimove dashboard and select 'Settings' then under the 'OptiMobile' section, select 'Mobile Push Config' and click the cog next to the Apple icon. Select APNs P8 and select your file, enter your other details and click 'Configure'.

### Configure your app capabilities and entitlements

In your app project settings use the "+ capability" button to add the Background Modes and Push Notifications capabilities, in Background Modes you should have the "Remote Notifications" mode checked.

> Note you must use a real device to test push notifications on iOS because simulators cannot register for push notifications.

### Supporting Pictures and Action Buttons in Notifications

When sending a push notification you can attach a picture or action buttons to it. They will show on iOS 10+ devices.

The notification will expand upon swiping the notification on devices supporting 3D Touch. In order to enable this functionality you need to add a Notification Service Extension to your application.

In order to enable Optimove to track the push notifications, you'll need to add a `Notification Service Extension` to your project for each App-target. This app extension creates a process that handles incoming Push Notifications manipulation. To add this extension to your app please follow the steps below:

1. Select `File > New > Target` on XCode
2. Select the Notification Service Extension target from the `iOS > Application` section
![Adding Notification Extension Service template](images/add-nse.png)
3. Click `Next`
4. Specify a name for your extension
5. Click `Finish`
6. In your `Podfile` add a new target matching the extension's name
7. Locate the `Notification Service Extension`'s `target` declaration
8. Add the `OptimoveNotificationServiceExtension` SDK to the target's dependencies list

If using CocoaPods, add the following to your Podfile and run `pod install`.

**`Podfile` code snippet**

```ruby
# The Optimove SDK supports iOS version 10 and higher
platform :ios, '10.0'

target 'My Application' do # Your app target
  use_frameworks!
  pod 'OptimoveSDK', '~> 5.0' # We've added this dependency in a previous step
end

target 'My Notification Extension' do # Your new extension target
  use_frameworks!
  pod 'OptimoveNotificationServiceExtension', '~> 5.0'
end
```

Then replace the contents of `NotificationService.swift` with the following lines:

```swift
import UserNotifications
import OptimoveNotificationServiceExtension

class NotificationService: UNNotificationServiceExtension {
    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        OptimoveNotificationService.didReceive(request, withContentHandler: contentHandler)
    }
}
```

Optimove's helper function automatically adds picture attachments and buttons to the notification content. You can modify the content before calling `didReceive` or replace the implementation with your own.

### Supporting push delivery tracking, dismissed tracking and badges

For push delivery tracking, dismissed tracking and badges to work correctly you need to

1. Set up a Notification Service Extension as described above
2. Add the `App Groups` capability to your App and Notification Service Extension targets
3. Set group to `group.{your.bundle.identifier}.optimove` for both targets

> Note that due to iOS limitations badge is not set when app is in the foreground

# Registering for & Handling Push Notifications - TS/JS side

The following sample code shows how to use Optimove to handle push notifications and deep links.

```ts
Optimove.setPushOpenedHandler((notification) => {
    // Called when a user taps on a push notification or its action buttons
});

Optimove.setPushReceivedHandler((notification) {
    // Called when a push is received with your app in the foreground
});

// When you are ready to request the push token from the user, call:
Optimove.pushRequestDeviceToken();
```