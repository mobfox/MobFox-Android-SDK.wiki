<!-- toc -->

* [MoPub](#mopub)
* [AdMob](#admob)
* [DFP](#dfp)
* [Chartboost](#chartboost)
* [AdColony](#adcolony)
* [Supersonic](#supersonic)
* [Vungle](#vungle)
* [Woobi](#woobi)
* [Facebook](#facebook)
* [Writing Custom Events](#writing-custom-events)

<!-- toc stop -->

Once a custom event is set up for a specific network, MobFox banners, interstitials and natives will get ads from that network in addition to ads from MobFox, increasing your fill rate.

## MoPub
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#installation).
1. Install the [MoPub Android SDK](https://github.com/mopub/mopub-android-sdk).
1. Place the [MobFox-Android-MoPub-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/MoPub) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup MoPub Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#banner) or [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) you created previously and load it - you should get an ad from the referred MoPub AdUnit.  

## AdMob
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [AdMob Android SDK](https://developers.google.com/admob/android/download).
1. Place the [MobFox-Android-AdMob-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/AdMob) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup AdMob Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) or [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) ads you created previously and load it - you should get an ad from the referred AdMob AdUnit. 

## DFP
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#installation).
1. Install the [DFP Android SDK](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start).
1. Place the [MobFox-Android-DFP-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/DFP) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup DFP Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#banner) or [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) you created previously and load it - you should get an ad from the referred DFP AdUnit.

## Chartboost
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#installation).
1. Install the [Chartboost Android SDK](https://answers.chartboost.com/hc/en-us/articles/201219545-Download-Integrate-the-Chartboost-SDK-for-Android).
1. Place the [MobFox-Android-Chartboost-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/Chartboost) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup Chartboost Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) you created previously and load it - you should get an ad from Chartboost.

## AdColony
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [AdColony Android SDK](https://github.com/AdColony/AdColony-Android-SDK).
1. Place the [MobFox-Android-AdColony-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/AdColony) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup AdColony Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. It's only possible to request **Interstitial** custom event ads from AdColony at the moment. 
Create a MobFox [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) ad.
1. Integrate the Interstitial ad you created previously and load it with the custom event publication ID (step 4) - you should get an ad from the referred AdColony ad.
1. In your activity, don't forget to call AdColony's resume and pause methods.             
YourActivity.java:
```java
...

@Override
protected void onResume() {
    super.onResume();
    AdColony.resume(this);
}

@Override
protected void onPause() {
    super.onPause();
    AdColony.pause();
}

...
```

## Supersonic
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#installation).
1. Install the [Supersonic Android SDK](https://developers.supersonic.com/android/sdk-integration/android-sdk/).
1. Place the [MobFox-Android-Supersonic-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/Supersonic) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup Supersonic Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) you created previously and load it - you should get an ad from Supersonic.

## Vungle
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [Vungle Android SDK](https://v.vungle.com/sdk).
1. In order to avoid index type conflicts, when integrating Vungle Please do not add the 'support-v4-18.0.0.jar' to the libs folder. MobFox's android support dependency imports necessary classes.
1. Place the [MobFox-Android-Vungle-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/Vungle) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup Vungle Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. It's only possible to request **Interstitial** custom event ads from AdColony at the moment. 
Create a MobFox [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) ad.
1. Integrate the Interstitial ad you created previously and load it with the custom event publication ID (step 4) - you should get an ad from the referred Vungle ad.
1. In your activity, in order to call Vungle's onPause and onResume methods, please declare another MobFox interstitial variable. The custom event interstitial returned from Vungle will be placed in this variable and will be calling Vungle's onPause and onResume methods on your activity's onPause and onResume events. See example below.          
YourActivity.java:
```java
...

public class CustomInterstitial extends Activity {
    
private Interstitial interstitial;
private Interstitial custom;
    
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.interstitial);

    interstitial = new Interstitial(this);

    final Activity self = this;

    InterstitialListener listener = new InterstitialListener() {
        @Override
        public void onInterstitialLoaded(Interstitial interstitial) {
            custom = interstitial;
            Toast.makeText(self, "interstitial ready", Toast.LENGTH_SHORT).show();

            //call show to display the interstitial when it finishes loading
            interstitial.show();
        }

        @Override
        public void onInterstitialFailed(Interstitial interstitial, Exception e) {
            custom = interstitial;
            Toast.makeText(self, e.getMessage(), Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialClosed(Interstitial interstitial) {
            custom = interstitial;
            Toast.makeText(self, "interstitial closed", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialFinished() {
             Toast.makeText(self, "interstitial finished", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialClicked(Interstitial interstitial) {
            custom = interstitial;
            Toast.makeText(self, "interstitial clicked", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialShown(Interstitial interstitial) {
            custom = interstitial;
            Toast.makeText(self, "interstitial shown", Toast.LENGTH_SHORT).show();
        }
    };

    interstitial.setListener(listener);
    interstitial.load("<your-publication-id>");
}

    @Override
    protected void onPause() {
        super.onPause();
        interstitial.onPause();
        if (custom != null) {
            custom.onPause();
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        interstitial.onResume();
        if (custom != null) {
            custom.onResume();
        }
    }
}

...
```

## Woobi
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Download and Integrate the Woobi Android SDK, follow instructions in [Here](http://more.woobi.com/woobi-sdk-integration).
1. While integrating Woobi SDK in your app keep the “appId” Woobi provides you.
1. Place the [Woobi-MobFox-1.0.0.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/Woobi) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Configuring Wooib’s plugin:
Please set up Woobi’s plugin in your app, before calling MobFox’s Interstitial.load():
    - To select interstitial Type: call WoobiMobFox.setWoobiAdToShow
(WoobiMobFox.WOOBI_AD.<PrefferedIAdType>​) PrefferedIAdType = {VIDGET, DISPLAY,
CAROUSEL}
    - Set up Woobi’s AppId: provide the Woobi SDK integration appId to the plugin
using the WoobiMobFox.setWoobiAppId method.
    - Set up a clientId (optional): If you wish to set up a client id use
WoobiMobFox.setWoobiClientId method.
1. Setup Woobi Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm) and add Woobi as a "Custom Event".
1. Integrate a MobFox [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) and load it with the custom event publication ID (step 4) - you should get an ad from the referred Woobi network.

## Facebook
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [Facebook Android SDK](https://developers.facebook.com/docs/android).
1. Place the [MobFox-Android-Facebook-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/Facebook) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup Facebook Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate a MobFox [banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#banner), [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) or [Native](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#native-ad) and load it with the custom event publication ID (step 4) - you should get an ad from the referred Facebook network.

## Writing Custom Events
[Writing Custom Events](Writing-Custom-Events)
