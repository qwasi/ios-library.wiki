Configuring your application is simple. This guide assumes you have an application to which you are adding the QWASI iOS SDK. For an example application, download and run the iOS [AcmePush](https://github.com/qwasi/ios-library/tree/master/Example) example.

### Requirements

This guide assumes you have knowledge of programming languages, _xCode_ with the _iOS SDK_ and an _Apple Developer Account_ with _iOS developer access_.

* Apple Developer : [https://developer.apple.com/programs/ios/](https://developer.apple.com/programs/ios/)

* The latest Xcode and iOS for development

* An iOS application provisioned for push. See the [iOS Getting Started Guide](getting-started#creating-and-configuring-your-ios-app-id)

* An iOS device connected to your Mac with a USB and configured in your [Provisioning Profile.](getting-started#create-a-provisioning-profile)


### Step 1 - Install Cocoapods

1- Download and install cocoapods from the Terminal using the following command:

```
$ gem install cocoapods
```

_Note: This may require administrative permission on your computer_

2-  Create a podfile for your project by navigating to your project directory and using the following command:

```
$ pod init
```

3-  Open the Podfile in the text editor of your choice and add the Qwasi dependency.

```cocoapod
platform :ios, '8.0'
use_frameworks!
source 'https://github.com/CocoaPods/Specs.git'

xcodeproj '<YourProjectName>.xcodeproj'

target "<ProjectName>" do
    pod 'Qwasi', '~>2.1.20-dev'
end
```

_Note: This podfile is for cocoapods version 1.0.0_

4- Update the cocoapod using the following command from the project directory:

```
$ pod update
```

5- Reopen your project using the newly created <YourProjectName>.xcodeproj

<br>![Step_5](https://raw.githubusercontent.com/qwasi/ios-library.wiki/Step_1.5.png)

[](Comment > For Step by Step instructions on creating a new application that receives push notifications from scratch visit the [Simple iOS Push App Tutorial](ios-simple-example).)


### Step 2 - Build Settings

1.  In the Project you must adjust the _Build Settings_ <span class="fa fa-long-arrow-right"></span> _Other Linker flags_ to contain **-ObjC**

2.  This setting can be found by selecting _All_ _Combined_ and typing _other linker_ in the search field
<br><br>![Step_2](https://raw.githubusercontent.com/qwasi/ios-library.wiki/Step_2.2c.png)

3.  Set the **Provisioning Profile - Debug** in the _Code Signing_ section.  If you do not see your Provisioning Profile with your _Bundle Identifier_ you will need to update your Apple Developer Account and/or Update the Accounts

4. Disable Bitcode in the build settings if not required for your project, failing to do so can result in compilation errors

<br>![Step_4](https://raw.githubusercontent.com/qwasi/ios-library.wiki/Step_4.png)

### Step 3 - Configure `AppDelegate.h` and `AppDelegate.m`

The `AppDelegate.h` needs to import the Qwasi header file.

```objc
#import <UIKit/UIKit.h>
#import "Qwasi.h" // If you have not added the header to the ProjectName-Prefix.pch
```

After importing the file, we are ready to begin using the Qwasi object. A major part of using the Qwasi libraries is utilizing the events driven by the system. 

Two basic types of events: 

- @"message" _An event generated when the device has received a message_

- @"location" _An event generated when the device has updated the location_

It is also possible to use the Qwasi library to generate custom events, but for now let's stick to using the default and set up our @"message" event listener in the init function.

```objc
@implementation AppDelegate

- (id) init {
    
    [super init];

    //here we are going to set up the message handler here to have only one instance running 
    [[Qwasi shared] on: @"message" listener: ^(QwasiMessage *message) {
        //Do with the message as you will
        }
    }];

}
```

We set this listener up in the "init" function in order to only have one handler. You can implement multiple across the device, but this will result in messages being handled multiple times. 

What comes next is setting up and registering our device with Qwasi. This is handled in the following steps:

1. Set the configuration 

2. Obtain/define the device/user token. This can be done in any order

3. Register the device

4. On a successful registration, save our device token if desired

    4a. Register for push

    4b. Set our location mode

    4c. Register for location updates

The code for achieving these steps is detailed below:

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // If we are using Sandbox Mode (for development only)
    #ifdef DEBUG
        [Qwasi shared].debug = YES;
    #endif

    //The Qwasi config for the shared Qwasi insance will be set to the values in the Qwasi.plist file, detailed later
    [Qwasi shared].config = [QwasiConfig default];

    //If we have saved the device token from an earlier installation, grab it from the defaults
    //Define DEVICE_TOKEN as a preprocessor if desired
    //NSString* deviceToken = [[NSuserDefaults standardUserDefaults] valueForKey: DEVICE_TOKEN];

    //Obtain the user token if we have saved it before, otherwise prompt user for another one
    //Definte USER_Token as a preprocessor if desired
    //NSString* userToken = [[NSUserDefaults standardUserDefaults] valueForKey: USER_TOKEN];

    //The first thing we do is register our device. If a device token is not provided, one will be generated by the server 
    [[Qwasi shared] registerDevice: deviceToken withUserToken: userToken success:^(NSString *deviceToken) {

        //If we want, save our device token for later in the user defaults
        //[[NSUserDefaults standardUserDefaults] setValue: deviceToken forKey: DEVICE_TOKEN];

        //Next we shall register for push 
        [Qwasi shared].pushEnabled = YES;

        //Then we need to set which background manager we will be using, foreground or background
        //I choose to use background here
        [Qwasi shared].locationManager = [QwasiLocationManager backgroundManager];
        [Qwasi shared].locationEnabled = YES;
    }];

    return YES;
}

```



### Step 4 - Configure your Application to communicate with QWASI

For your application to communicate with QWASI it must set the following properties.

1.  The _App Id_ you received from your QWASI Account Manager.

2.  The _API Key_ you received from your QWASI Account Manager.

3.  _Optional_ - if you are using a QWASI API Server other than https://api.qwasi.com/v1 you will also need an _API URL_ as well

You can configure these properties either in code by calling `[[Qwasi shared] configureWithApplication]` or by adding a `Qwasi.plist` file to your project.

#### 4.1.1 Setting the properties programatically

To set the properties in code you should call `configureWithApplication` in your `AppDelegate.m` as follows

```objc
[[Qwasi shared] configureWithApplication:(NSString *) withApiKey:(NSString *) withApiUrl:(NSString *)];
```

#### 4.1.2 Configuring a Qwasi.plist file

1.  In the _xCode Project Navigator_ drill down into the _Supporting Files_ and create a _New File_ (by right clicking).

2.  Select _Property List_ and press _Next_

3.  Save the file with the name _Qwasi.plist_

4.  Create an `appId` property by clicking on the <span class="fa fa-plus-circle"></span> as shown below.

5.  Set the `appId` value to the _App Id_ you received from your QWASI Account Manager.

6.  Also create a `apiKey` property and set the value to the _API Key_ you received from your QWASI Account Manager.

7.  _Optional_ - if you are using a QWASI API Server other than https://api.qwasi.com/v1 you can add `apiUrl` as well

<br><br>![Step_1](https://raw.githubusercontent.com/qwasi/ios-library/Step_4.7.png)

#### Sending a Push Notification.

The most simple way to test sending a Push Notification to your App is using `curl`.  Notice that the API KEY and APP ID are required.  The "to" parameter can be a user token set in the app OR for tags use `"tags":["baseball"]`.  Your API server may be different in production.

```
curl -X POST -H Content-Type:application/json -H X-QWASI-API-KEY:YOUR_API_KEY -H X-QWASI-APP-ID:YOUR_APP_ID -H Cache-Control:no-cache -H -d '{
        "jsonrpc":"2.0",
        "id":1234,
        "method":"message.send",
        "params": {
           "to": ["552ff2bad51692823f868e4f"],
            "notification": {
               "text": "This is a test"
            },
            "payload": "This is a short message.",
            "options": {
               "encodedPayload": false
            }
        }
    }' https://api.qwasi.com/v1
```
#### Event Notifications

If you would like to send application usage or notifications back to your systems, or to your QWASI AIM Account, we suggest using the built in Event Notification Service. Events can be anything you dream up. The data you send back to QWASI is an `NSDictionary` object, so it can contain anything.

```objc
[[NotificationManager shared] postEvent: @"Foo" withData: @{@"SomeField" : @"SomeValue"}];
```
#### Enabling Location Services

If your QWASI account has Location Services enabled, you can begin tracking your app location usage by adding the following line after the app has successfully registered with QWASI.
<!--For more information on how Locations and Beacons are managed with the QWASI SDK visit the [Location Services Guide](location).-->

```objc
[LocationManager shared].enabled = YES;
```