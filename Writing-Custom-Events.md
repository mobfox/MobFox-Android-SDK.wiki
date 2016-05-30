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