```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

namespace Omnilatent.AdsMediation.MAXWrapper
{
    public class HandleMAXMessage
    {
        [RuntimeInitializeOnLoadMethod]
        // Start is called before the first frame update
        static void Initialize()
        {
            MAXAdsWrapper.onInterAdLoadFailedEvent += OnInterAdLoadFailedEvent;
            MAXAdsWrapper.onInterAdDisplayFailedEvent += OnInterAdDisplayFailedEvent;
            //MAXAdsWrapper.onInterAdLoadedEvent += OnInterAdLoadedEvent;
            MAXAdsWrapper.onInterAdDisplayedEvent += OnInterAdDisplayedEvent;
            //MAXAdsWrapper.onInterAdClickedEvent += OnInterAdClickedEvent;
            //MAXAdsWrapper.onInterAdClickedEvent += OnInterAdClickedEvent;
            //MAXAdsWrapper.onInterAdHiddenEvent += OnInterAdHiddenEvent;
            MAXAdsWrapper.onInterAdRevenuePaidEvent += OnInterAdRevenuePaidEvent;

            MAXAdsWrapper.onRewardAdDisplayFailedEvent += OnInterAdDisplayFailedEvent;
            MAXAdsWrapper.onRewardAdLoadFailedEvent += OnInterAdLoadFailedEvent;
            MAXAdsWrapper.onRewardAdRevenuePaidEvent += OnInterAdRevenuePaidEvent;
            MAXAdsWrapper.onRewardAdDisplayedEvent += OnInterAdDisplayedEvent;

            MAXAdsWrapper.onBannerAdLoadFailedEvent += OnInterAdLoadFailedEvent;
            MAXAdsWrapper.onBannerAdRevenuePaidEvent += OnInterAdRevenuePaidEvent;
            MAXAdsWrapper.onBannerAdLoadedEvent += OnBannerAdLoaded;

            MAXAdsWrapper.onAOAdDisplayEvent += OnInterAdDisplayedEvent;
        }

        private static void OnBannerAdLoaded(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            Debug.Log($"MAX Ad loaded. Placement: {adPlacement} - ID: {adInfo.AdUnitIdentifier}");
        }

        private static void OnInterAdDisplayedEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            Debug.Log($"MAX Ad displayed. Placement: {adPlacement} - ID: {adInfo.AdUnitIdentifier}");
        }

        private static void OnInterAdRevenuePaidEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            if (adInfo.Revenue < 0)
            {
                Debug.LogError($"MAX Ad revenue for placement {adPlacement} returned {adInfo.Revenue} due to an error.");
            }
            else
            {
#if ADJUST_UNITY
                AdjustUnity.AdjustWrapper.TrackRevenueMAX(adInfo.Revenue, "USD", adInfo.NetworkName, adInfo.AdUnitIdentifier, adInfo.Placement);
#endif
            }
        }

        private static void OnInterAdLoadFailedEvent(AdPlacement.Type adPlacement, MaxSdkBase.ErrorInfo error)
        {
            HandleAdsManagerMessage.LogError(error.Message, adPlacement.ToString());
        }

        private static void OnInterAdDisplayFailedEvent(AdPlacement.Type adPlacement, MaxSdkBase.ErrorInfo error)
        {
            HandleAdsManagerMessage.LogError(error.Message, adPlacement.ToString());
        }
    }
}
```