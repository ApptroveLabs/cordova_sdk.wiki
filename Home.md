# cordova-sdk

## Table of Content

### Integration

- [Quick start guide](#qs-add-trackier-sdk)
  - [Add Cordova SDK to your app ](#qs-add-sdk)
- [Integrate and Initialize the Trackier SDK](#qs-implement-trackier-sdk)
  - [Retrieve your dev key](#qs-retrieve-dev-key)
  - [Initialize the SDK](#qs-initialize-trackier-sdk)
- [Events Tracking](#qs-track-event)
  - [Retrieve Event Id from dashboard](#qs-retrieve-event-id)
  - [Built-in Events](#qs-built-in)
  - [Customs Events](#qs-customs-events)
  - [Revenue Event Tracking](#qs-track-event-with-currencey)
  - [Pass the custom params in events](#qs-add-custom-parms-event)
  - [Passing User Data to SDK](#qs-add-user-data) 
  - [Passing Additional Data](#qs-add-additional-data)
- [Track Uninstall](#qs-track-uninstall-android)
- [SDK Signing](#qs-sdk-signing)
- [Proguard Settings](#qs-progaurd-trackier-sdk)

## <a id="qs-add-trackier-sdk"></a>Quick start guide

We have created a example app for the cordova sdk integration. 

Please check the [Example](https://github.com/trackier/cordova_sdk/tree/main/example-ionic-app) directory for know to how the `Trackier SDK` can be integrated.

### <a id="qs-add-sdk"></a>Add Cordova SDK to your app

Basic integration First, download the library from npm:

    $ npm install trackier/cordova_sdk

In case you are using Ionic Native, you can add our SDK from ionic-native repo:

### <a id="qs-implement-trackier-sdk"></a>Integrate and Initialize the Trackier SDK

### <a id="qs-retrieve-dev-key"></a>Retrieve your dev key

For initialising the Trackier SDk. First, We need to generate the Sdk key from the Trackier MMP panel.

Following below are the steps to retrieve the development key:-

- Login your Trackier Panel
- Select your application and click on Action button and login as
- In the Dashboard, Click on the` SDK Integration` option on the left side of panel. 
- under on the SDK Integration, You will be get the SDK Key.

After follow all steps, Your SDK key look like the below screenshot

Screenshot[1]

<img width="1000" alt="Screenshot 2022-06-10 at 3 46 48 PM" src="https://user-images.githubusercontent.com/16884982/173044860-a540706c-ad10-4174-aaf0-7cf9290fc949.png">

#### <a id="qs-initialize-trackier-sdk"></a>Integrate the Trackier SDK in the Cordova Application.

#### Integrate the SDK into your app:

The Trackier SDK automatically registers with the Cordova events deviceready, resume and pause.

Depending on whether you build your app for testing or for production, you must set environment with one of these values:

    TrackierEnvironment.Development
    TrackierEnvironment.Production
    TrackierEnvironment.Testing

In your index.js file after you have received the deviceready event, add the following code to initialize the Trackier SDK:

    var trackierConfig = new TrackierConfig("xxxx-xx-4505-bc8b-xx",TrackierEnvironment.Development);
    this.trackierCordovaPlugin.initializeSDK(trackierConfig);


In case you are using ionic native application:

1)Register the provider at app.module.ts:

 You need to import the plugin and add the provider into app.module.ts, so add the import line and the provider in @NgModule:

    import { TrackierCordovaPlugin} from '@ionic-native/trackier-cordova-plugin/ngx';

    @NgModule({
    providers: [
        TrackierCordovaPlugin
    ]
    })


For Event Tracking :

1)Event track with Trackier Cordova SDK:

    var trackierEvent = new TrackierEvent(TrackierEvent.UPDATE);
    trackierEvent.setParam1("XXXXXX");
    trackierEvent.setParam2("kkkkkkk");
    TrackierSDK.trackEvent(trackierEvent);


2)Event track with currency and revenue with Trackier Cordova SDK:

    var trackierEvent = new TrackierEvent(TrackierEvent.UPDATE);
    trackierEvent.setParam1("XXXXXX");
    trackierEvent.setParam2("kkkkkkk");
    trackierEvent.setRevenue(2.5);
    trackierEvent.setCurrency("USD");
    TrackierSDK.trackEvent(trackierEvent);
    
    
## <a id="qs-progaurd-trackier-sdk"></a>Proguard Settings 

If your app is using proguard then add these lines to the proguard config file 

``` 
  -keep class com.trackier.sdk.** { *; }
  -keep class com.google.android.gms.common.ConnectionResult {
      int SUCCESS;
  }
  -keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {
      com.google.android.gms.ads.identifier.AdvertisingIdClient$Info getAdvertisingIdInfo(android.content.Context);
  }
  -keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {
      java.lang.String getId();
      boolean isLimitAdTrackingEnabled();
  }
  -keep public class com.android.installreferrer.** { *; }
```

    
