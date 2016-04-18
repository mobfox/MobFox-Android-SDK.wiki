Adapters enable you to use the MobFox SDK inside other ad networks SDK's that you are using. This way you can display MobFox ads in addition to ads from other host networks.

# MoPub

1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#installation).
1. Install the [MoPub Android SDK](https://github.com/mopub/mopub-android-sdk).
1. Download the [MobFox-Android-MoPub-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/MoPub) and Place it in your application's libs folder
(next to your src folder).
1. Add MobFox-Android-MoPub-Adapter.jar as a dependency in your gradle.build file.
1. See the docs in MoPub for creating and integrating [Banner](https://dev.twitter.com/mopub/android/banner) / [Interstitial](https://dev.twitter.com/mopub/android/interstitial) ads.
1. Create a MobFox [publication](http://help.mobfox.com/Publisher-Platform/).
1. See the docs in MoPub for implementing [custom networks](https://dev.twitter.com/mopub/ui-setup/network-setup-custom-native) on the MoPub ads previously created.
1. For banner ads use this CUSTOM EVENT CLASS ```com.mobfox.sdk.adapters.MoPubBannerAdapter``` 
and in CUSTOM EVENT CLASS DATA input: 
```{"invh":"<your-publication-hash>"}```
Use your required MobFox's publication hash.
1. For interstitial (fullscreen) ads use this CUSTOM EVENT CLASS ```com.mobfox.sdk.adapters.MoPubInterstitialAdapter```
and in CUSTOM EVENT CLASS DATA input: 
```{"invh":"<your-publication-hash>"}```
Use your required MobFox's publication hash.
![MoPub Set up Custom Native Network](https://raw.githubusercontent.com/mobfox/MobFox-Android-SDK-Core-Lib/master/resources/mopubAdapter.png)
1. Now, when calling your MoPub ads, you should get the respective MobFox ads.
1. Extra data can be passed to MobFox using the MoPub's localExtras object. 
"gender", "age" and "location" are supported at the moment.
In your MoPub integration code create a new HashMap, and put the extra data in it (e.g. "gender"):
```java
// ...
Map<String, Object> localExtras = new HashMap<>();
localExtras.put("gender", gender);
// ...
```
* location:
   * key: "location"
   * format: Location (java class)
* gender:
   * key: "gender"
   * format: String
   * value: "m|f"
* age:
   * key: "age"
   * format: Integer

After putting all the data needed in the localExtras HashMap, pass it to the moPubView object: 
```java
// ...
moPubView.setLocalExtras(localExtras);
// ...
```
The data will be appended to your MobFox request.

#AdMob
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [AdMob Android SDK](https://developers.google.com/admob/android/download).
1. Place the [MobFox-Android-AdMob-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/AdMob) in your application's libs folder
(next to your src folder) and add it as a dependency in your ```gradle.build``` file.
1. In your AdMob control panel:
 *  Click the ```Monetize``` tab.
 *  Under ```All Apps``` select your app.
 *  On the relevant ```Ad Unit```, click the ```ad sources``` link.
 *  Click the ```+ New ad network``` button.
 * ***Do not*** select the MobFox network from the list but rather click the ```+ Custom event``` button.
 * In the form fill:
    * ```Class Name``` -```com.mobfox.sdk.adapters.AdMobBannerAdapter``` or ```com.mobfox.sdk.adapters.AdMobInterstitialAdapter``` for interstitial
    * ```Label``` - ```MobFox```
    * ```Parameter``` - your MobFox publication hash

More AdMob custom event documentation can be found here: (https://developers.google.com/admob/android/custom-events).
1. Integrate the AdMob [Banner](https://developers.google.com/admob/android/banner) or [Interstitial](https://developers.google.com/admob/android/interstitial) you created previously and load it - you should get an ad from the referred MobFox publication. 

#DFP
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [DFP Android SDK](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start).
1. Place the [MobFox-Android-AdMob-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/AdMob) in your application's libs folder
(next to your src folder) and add it as a dependency in your ```gradle.build``` file.
1. In your DFP control panel:
 *  Click the ```Monetize``` tab.
 *  Under ```All Apps``` select your app.
 *  On the relevant ```Ad Unit```, click the ```ad sources``` link.
 *  Click the ```+ New ad network``` button.
 * ***Do not*** select the MobFox network from the list but rather click the ```+ Custom event``` button.
 * In the form fill:
    * ```Class Name``` -```com.mobfox.sdk.adapters.DFPBannerAdapter``` or ```com.mobfox.sdk.adapters.DFPInterstitialAdapter.java``` for interstitial
    * ```Label``` - ```MobFox```
    * ```Parameter``` - your MobFox publication hash

More DFP custom event documentation can be found here: (https://developers.google.com/mobile-ads-sdk/docs/dfp/android/custom-events).
1. Integrate the DFP [Banner](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/banner) or [Interstitial](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/interstitial) you created previously and load it - you should get an ad from the referred MobFox publication. 