Adapters enable you to use the MobFox SDK inside other ad networks SDK's that you are using. This way you can display MobFox ads in addition to ads from other host networks.

#AdMob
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