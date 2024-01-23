## Dependencies
Để track thời gian load quảng cáo thì cần thêm class `AdTrackingEvent` ở đây: https://gitlab.volio.vn/-/snippets/12.

Nếu không track thời gian load quảng cáo thì không cần thêm class `TrackingEventUtils`, bỏ những dòng liên quan đến class đó đi.

## HandleMAXMessage:
```
using System;
using System.Collections;
using System.Collections.Generic;
using Firebase.Analytics;
using UnityEngine;

namespace Omnilatent.AdsMediation.MAXWrapper
{
    public class HandleMAXMessage
    {
        private const string ad_unit_id = "ad_unit_id";
        private const string precision_type = "precision_type";
        private static TrackingEventUtils _trackingEventUtil;
        private const string ad_impression = "ad_impression";

        [RuntimeInitializeOnLoadMethod]
        // Start is called before the first frame update
        static void Initialize()
        {
            _trackingEventUtil = new TrackingEventUtils();
            MAXAdsWrapper.onInterAdLoadFailedEvent += OnInterAdLoadFailedEvent;
            MAXAdsWrapper.onInterAdDisplayFailedEvent += OnInterAdDisplayFailedEvent;
            MAXAdsWrapper.onInterAdDisplayedEvent += OnInterAdDisplayedEvent;
            //MAXAdsWrapper.onInterAdClickedEvent += OnInterAdClickedEvent;
            //MAXAdsWrapper.onInterAdClickedEvent += OnInterAdClickedEvent;
            //MAXAdsWrapper.onInterAdHiddenEvent += OnInterAdHiddenEvent;
            MAXAdsWrapper.onInterAdRevenuePaidEvent += OnInterAdRevenuePaidEvent;
            MAXAdsWrapper.onInterAdRequestedEvent += OnInterAdRequestedEvent;
            MAXAdsWrapper.onInterAdLoadedEvent += OnInterAdLoadedEvent;


            MAXAdsWrapper.onRewardAdDisplayFailedEvent += OnInterAdDisplayFailedEvent;
            MAXAdsWrapper.onRewardAdLoadFailedEvent += OnInterAdLoadFailedEvent;
            MAXAdsWrapper.onRewardAdRevenuePaidEvent += OnRewardAdRevenuePaidEvent;
            MAXAdsWrapper.onRewardAdDisplayedEvent += OnInterAdDisplayedEvent;
            MAXAdsWrapper.onRewardAdRequestedEvent += OnRewardAdRequested;
            MAXAdsWrapper.onRewardAdLoadedEvent += OnRewardAdLoaded;

            MAXAdsWrapper.onBannerAdLoadFailedEvent += OnInterAdLoadFailedEvent;
            MAXAdsWrapper.onBannerAdRevenuePaidEvent += OnBannerAdRevenuePaidEvent;
            MAXAdsWrapper.onBannerAdRequestedEvent += OnBannerAdRequested;
            MAXAdsWrapper.onBannerAdLoadedEvent += OnBannerAdLoaded;

            MAXAdsWrapper.onAOAdDisplayEvent += OnInterAdDisplayedEvent;
            MAXAdsWrapper.onAOAdRevenuePaidEvent += OnAppOpenAdRevenuePaidEvent;
            MAXAdsWrapper.onAOAdRequestedEvent += OnAppOpenAdRequestedEvent;
            MAXAdsWrapper.onAOAdLoadedEvent += OnAppOpenAdLoadedEvent;
        }

        private static void OnInterAdRequestedEvent(AdPlacement.Type adPlacement)
        {
            _trackingEventUtil.interstitialPaidEvent.TimeData.Restart();
        }

        private static void OnInterAdLoadedEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            _trackingEventUtil.interstitialPaidEvent.TimeData.Stop();
        }

        private static void OnInterAdDisplayedEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            Debug.Log($"MAX Ad displayed. Placement: {adPlacement} - ID: {adInfo.AdUnitIdentifier}");
        }

        private static void OnInterAdRevenuePaidEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            OnAdRevenuePaidEvent(adPlacement, adInfo);
            _trackingEventUtil.LogAdResponse(adPlacement, adInfo, _trackingEventUtil.interstitialPaidEvent);
        }

        private static void OnInterAdLoadFailedEvent(AdPlacement.Type adPlacement, MaxSdkBase.ErrorInfo error)
        {
            HandleAdsManagerMessage.LogError(error.Message, adPlacement.ToString());
        }

        private static void OnInterAdDisplayFailedEvent(AdPlacement.Type adPlacement, MaxSdkBase.ErrorInfo error)
        {
            HandleAdsManagerMessage.LogError(error.Message, adPlacement.ToString());
        }

        private static void OnRewardAdRequested(AdPlacement.Type adPlacement) { _trackingEventUtil.rewardAdPaidEvent.TimeData.Restart(); }

        private static void OnRewardAdLoaded(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            _trackingEventUtil.rewardAdPaidEvent.TimeData.Stop();
        }

        private static void OnRewardAdRevenuePaidEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            OnAdRevenuePaidEvent(adPlacement, adInfo);
            _trackingEventUtil.LogAdResponse(adPlacement, adInfo, _trackingEventUtil.rewardAdPaidEvent);
        }

        private static void OnBannerAdRequested(AdPlacement.Type adPlacement) { _trackingEventUtil.bannerAdPaidEvent.TimeData.Restart(); }

        private static void OnBannerAdLoaded(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            Debug.Log($"MAX Ad loaded. Placement: {adPlacement} - ID: {adInfo.AdUnitIdentifier}");
            _trackingEventUtil.bannerAdPaidEvent.TimeData.Stop();
        }

        private static void OnBannerAdRevenuePaidEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            OnAdRevenuePaidEvent(adPlacement, adInfo);
            _trackingEventUtil.LogAdResponse(adPlacement, adInfo, _trackingEventUtil.bannerAdPaidEvent);
        }

        private static void OnAppOpenAdRequestedEvent(AdPlacement.Type adPlacement)
        {
            _trackingEventUtil.appOpenAdPaidEvent.TimeData.Restart();
        }

        private static void OnAppOpenAdLoadedEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            _trackingEventUtil.appOpenAdPaidEvent.TimeData.Stop();
        }

        private static void OnAppOpenAdRevenuePaidEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
        {
            OnAdRevenuePaidEvent(adPlacement, adInfo);
            _trackingEventUtil.LogAdResponse(adPlacement, adInfo, _trackingEventUtil.appOpenAdPaidEvent);
        }

        private static void OnAdRevenuePaidEvent(AdPlacement.Type adPlacement, MaxSdkBase.AdInfo adInfo)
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
                #if OMNILATENT_APPSFLYER_WRAPPER
                AppsFlyerWrapperNS.AppsFlyerWrapper.TrackRevenueMAX(adInfo.Revenue, "USD", additionalData: new Dictionary<string, string>()
                {
                    { ad_unit_id, adPlacement.ToString() },
                    { precision_type, adInfo.RevenuePrecision.ToString() }
                });
                #endif
                FirebaseManager.LogEvent(ad_impression, new[]
                {
                    new Parameter("ad_platform", "AppLovin"),
                    new Parameter("ad_source", adInfo.NetworkName),
                    new Parameter("ad_unit_name", adInfo.AdUnitIdentifier),
                    new Parameter("ad_format", adInfo.AdFormat),
                    new Parameter("value", adInfo.Revenue),
                    new Parameter("currency", "USD"), // All AppLovin revenue is sent in USD
                });
            }
        }
    }
}
```


## TrackingEventUtils:

```
using Firebase.Analytics;

namespace Omnilatent.AdsMediation.MAXWrapper
{
    public class TrackingEventUtils
    {
        public AdTrackingEvent interstitialPaidEvent;
        public AdTrackingEvent rewardAdPaidEvent;
        public AdTrackingEvent bannerAdPaidEvent;
        public AdTrackingEvent appOpenAdPaidEvent;
        
        public const string placement_id = "placement_id";
        public const string ad_unit_id = "ad_unit_id";
        public const string precision_type = "precision_type";
        public const string revenue_micro = "revenue_micro";
        public const string ad_source_id = "ad_source_id";
        public const string ad_source_name = "ad_source_name";
        public const string loading_time = "loading_time";
        public const string error_reason = "error_reason";

        public TrackingEventUtils()
        {
            interstitialPaidEvent = new AdTrackingEvent(TrackingConst.paid_ad_interstitial.Value());
            rewardAdPaidEvent = new AdTrackingEvent(TrackingConst.paid_ad_rewarded.Value());
            bannerAdPaidEvent = new AdTrackingEvent(TrackingConst.paid_ad_banner.Value());
            appOpenAdPaidEvent = new AdTrackingEvent(TrackingConst.paid_ad_open_ads.Value());
        }
        
        public void LogAdResponse(AdPlacement.Type adPlacementType, MaxSdkBase.AdInfo adInfo, AdTrackingEvent adTrackingEvent)
        {
            FirebaseManager.LogEvent(adTrackingEvent.EventName,
                new Parameter(placement_id, adPlacementType.ToString()),
                new Parameter(ad_unit_id, adInfo.AdUnitIdentifier),
                // new Parameter(ad_unit_name, MAXAdID.GetAdName(adPlacementType)),
                new Parameter(precision_type, adInfo.RevenuePrecision),
                new Parameter(revenue_micro, (int)(adInfo.Revenue * 1000000d)),
                new Parameter(ad_source_id, null),
                new Parameter(ad_source_name, adInfo.NetworkName),
                new Parameter(loading_time, adTrackingEvent.TimeData.GetTime())
            );
        }
    }
}
```