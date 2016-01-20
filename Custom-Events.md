Once a custom event is set up for a specific network, MobFox banners and interstitials will get ads from that network in addition to ads from MobFox, increasing your fill rate.

# MoPub
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [MoPub Android SDK](https://github.com/mopub/mopub-android-sdk).
1. Place the [MobFox-Android-MoPub-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/MoPub) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup MoPub Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) or [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) you created previously and load it - you should get an ad from the referred MoPub AdUnit.  

# AdMob
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [AdMob Android SDK](https://developers.google.com/admob/android/download).
1. Place the [MobFox-Android-AdMob-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/AdMob) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Declare AdMobInterstitialActivity in your application AndroidManifest.xml file.
AndroidManifest.xml:
```java
...

<activity android:name="com.mobfox.sdk.adapters.AdMobInterstitialActivity"
    android:label="@string/app_name">
</activity>

...
```
1. Setup MoPub Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate the [Banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) or [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib) you created previously and load it - you should get an ad from the referred AdMob AdUnit. 

# AdColony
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

# Vungle
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [Vungle Android SDK](https://v.vungle.com/sdk).
* sdsd
1. Place the [MobFox-Android-Vungle-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/AdColony) in your application's libs folder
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