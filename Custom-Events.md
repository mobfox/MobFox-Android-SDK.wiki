<!-- toc -->

* [MoPub](#mopub)
* [AdMob](#admob)
* [AdColony](#adcolony)
* [Vungle](#vungle)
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

## Facebook
1. Install the [MobFox Android SDK Core](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib).
1. Install the [Facebook Android SDK](https://developers.facebook.com/docs/android).
1. Place the [MobFox-Android-Facebook-Adapter.jar](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/tree/master/thirdPartyNetworks/Facebook) in your application's libs folder
(next to your src folder) and add it as a dependency in your gradle.build file.
1. Setup Facebook Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Integrate a MobFox [banner](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#banner), [Interstitial](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#interstitial) or [Native](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib#native-ad) and load it with the custom event publication ID (step 4) - you should get an ad from the referred Facebook network.

## Writing Custom Events

### Banner
You must implement the following interface:
```java
package com.mobfox.sdk.customevents;

import android.content.Context;
import java.util.Map;

public interface CustomEventBanner {
    void loadAd(Context context, CustomEventBannerListener listener, String networkID, Map<String, Object> params);
}

```

If the name of the network you are writing the custom event to is ```XXX``` your custom event class must be named ```com.mobfox.sdk.customevents.XXX```.

### Interstitial
You must implement the following interface:
```java
package com.mobfox.sdk.customevents;

import android.content.Context;

import java.util.Map;

public interface CustomEventInterstitial {
    void loadInterstitial(Context context, CustomEventInterstitialListener listener, String networkID, Map<String, Object> params);
    void showInterstitial();
}
```

If the name of the network you are writing the custom event to is ```XXX``` your custom event class must be named ```com.mobfox.sdk.customevents.XXXInterstitial```.
