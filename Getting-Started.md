## Introduction to the QWASI iOS SDK
Building an Application using the QWASI iOS SDK (Open Source) requires several steps prior to coding. This document assumes all Apple iOS Developer accounts have been setup and established. We will guide you through:

*  Preparing the [iOS App ID](#creating-and-configuring-your-ios-app-id)

*  Creating the [APNs Push Certificates](#create-a-push-certificate-for-your-ios-application) for Development and Production.

*  Creating the [iOS Provisioning Profile](#create-a-provisioning-profile)

The next document will assist you in configuring your App and ensuring it has been initialized in Xcode and is ready for integration with the QWASI iOS SDK.  This document will provide the reader with a guide to the creation of a proper iOS provisioning profile, generating APNs Push Certificates and the setting up of Xcode.

## Requirements

Knowledge of programming languages, the iOS SDK and an account with iOS developer access is required.

*  Apple: [https://developer.apple.com/programs/ios/](https://developer.apple.com/programs/ios/)

*  The latest Xcode and iOS for development

##	Creating and Configuring your iOS App ID

> **_Please Note: If you have already provisioned an application, this section can be skipped._**

1. Open a browser to [https://developer.apple.com](https://developer.apple.com/membercenter) and login with a valid iOS Developer Account.

2. Follow the _Certificates, Identifiers, and Profiles_ link in **Developer Program Resources** section.<br><br> ![Developer Program Resources](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/AppID_2.png)

3. Select _iOS Apps <span class="fa fa-long-arrow-right"></span> Identifiers_ in the **Certificates, Identifiers and Profiles** page.<br><br>  ![Certificates, Identifiers and Profiles](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/AppID_3.png)

4. Create an _iOS App ID_ by pressing the <span class="fa fa-plus"></span> icon in the upper right corner. <br><br>  ![Create New Profile](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/AppID_4.png)

5. Configure your _App ID_ and specify a _Bundle ID_. Your _Bundle ID_ should contain your _App Name_ such as `com.company.AppName`. Take note of your _Bundle ID_ for your app. This will be used later to configure the QWASI Push Channel.<br><br><small>(The following two screen shots are from the same App ID Registration page)</small><br><br> ![Configure AppID](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/AppID_5a.png)<br> Also, you must select _Push Notifications_ in the *App Services Section* if you wish to use QWASI Push Notifications<br><br> ![Configure AppID](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/AppID_5b.png)

6. Confirm your App ID and press _Submit_<br><br>  ![Confirm APP ID](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/AppID_6.png)


## Create a Push Certificate for your iOS Application

> **_Please Note: If you have already provisioned an application for push and created the Application Certificates, this section does not apply._**

> Apple makes a distinction between development and production (distribution) profiles for applications. This section describes the process for provisioning an ‘in-development’ application. The process for production applications is analogous. The following are the steps to complete this task.

1. Select _iOS Apps <span class="fa fa-long-arrow-right"></span> Identifiers_ in the '**Certificates, Identifiers and Profiles**' page.<br><br>  ![Certificates, Identifiers and Profiles](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_1_v2.png)

2. Click on Application you wish to generate the New Certificate for from the list of App IDs. (In this case we will be selecting _NewPushApp_)<br><br> ![Certificates](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_2_v2.png)

3. Click _Edit_ to edit the App ID.

4. Scroll down to _Push Notifications_ - enable it by selecting the check box if it's not already. Push the _Create Certificate_ button.
<br><br>
![Certificates](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_4_v2.png)

5. Follow the instructions to create a Certificate Request (CSR). ![Certificate Request](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_5.png)

6. Upload the CSR you just created and _Generate_ the certificate ![Generate Certificate](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_6.png)

7. Once your certificate is ready – _Download_ the certificate.![Download Certificate](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_7.png)

8. Double click on the certificate in your Downloads folder and Keychain Access will open.  The certificate should be in the *login* Keychain under *My Certificates*. You'll find the certificate with a prefix of _Apple Development IOS Push Services_ followed by the identifier you chose. If it is not, you may need to exit Keychain and open it again. This step is often the most difficult part of the process.

9. Click on the little gray triangle to expand the certificate and unveil the private key.

10. Select both the certificate and the private key.<br><br>![Select Certificate and Private Key](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_10.png)

11. Choose the menu File > Export Items…<br><br>![Export Items](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_11.png)

12. Choose a location and a file name and _Save_ the certificate as a _Personal information Exchange (.p12)_ file.

13. Insert a password and verify it.<br><br> ![Password](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_13.png)

14. Now you'll be asked to insert the Password of your current account on your Mac

15. Click _Allow_ or _Always Allow_.<br><br>![Allow or Always Allow](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Cert_15.png)

16. You are now finished creating your p12 Push Certificate.

**_Please Note: You will need to provide this certificate file to configure your QWASI Push Channel. You will then need to follow the same steps above to create a Production Certificate.  Please provide these certificates, the certificate passwords and bundle identifier to your Account Representative._**

<br><br>

##	Create a Provisioning Profile

The Provisioning Profile is necessary in order to install your development applications on devices that you will use for development and testing.

1. Select _iOS Apps <span class="fa fa-long-arrow-right"></span> Provisioning Profiles_ in the **Certificates, Identifiers and Profiles** page.

2. Click on the <span class="fa fa-plus"></span> to create a new profile.<br><br> ![Provisioning Profile](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Prov_2.png)

3. From the _Development section_, select _iOS App Development_ and click _Continue_.<br><br> ![Provisioning Profile Dev](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Prov_3.png)

4. Select the _App ID_ for your application and click _Continue_.<br><br> ![Provisioning Profile Dev](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Prov_4.png)

5. You will be asked to select any certificates you want to include in the profile. Only the developers chosen here will be able to work with the application in Xcode. Choose your certificate and click ‘Continue’.<br><br> ![Provisioning Profile Developers](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Prov_5.png)

6. On the next screen you will be able to select the valid testing devices. Select as many as you like, you can change this later. To add more devices, plug the device into your Mac and use the **Xcode Organizer**<br><br>![Select Test Devices](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Prov_6.png)

7. On the following screen you will name the profile, then click _Generate_. <br><br>![Select Test Devices](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/iOSSDK/Prov_7.png)

8. The Provisioning Profile is now ready.  Download the profile and open it. Xcode will launch and the profile will be installed.

**_You are now ready to begin creating your application. In the next section we will walk you through creating your application and configuring it for Push and Location using the QWASI Framework._**
<br><br>