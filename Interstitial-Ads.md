#####Class

FSAdInterstitialAdLoader				

---

##### How to set Test Mode

Please set test mode on development phase.

**Any requests from app on development will not be profitable.**

**Too many requests considered as fraudulent from app on development, app or ad unit will be rejected from service.**


How To Set Test Mode

Don't forget to set test mode off right before apply your app!


---

#####Instance

```objective-c
FSAdInterstitialAdLoader *obj = [FSAdInterstitialAdLoader sharedInstance]
```

####Properties

*Delegate  
delegate


####Useage
```objective-c
AdInterstitialAdUnitId : AdUnitId for interstitial unit
```

(1) Import header class
```objective-c
#import <FSAdNetwork/FSAdInterstitialAdLoader.h>            
```

(2) Assign view controller to delegate
```objective-c
 [FSAdInterstitialAdLoader sharedInstance].delegate = self            
```

(3) Initialize ad unit
```objective-c
[[FSAdInterstitialAdLoader sharedInstance] initAd:AdInterstitialAdUnitId intervalTime:0 skipCount:0];
```

(4) start loading
```objective-c
- (void)finishInitAdFSAdInterstitial:(FSAdInterstitialAdLoader *)sender {
    [[FSAdInterstitialAdLoader sharedInstance] loadAd:AdInterstitialAdUnitId];
}
```

(5) display ad
```objective-c
[[FSAdInterstitialAdLoader sharedInstance] showAd:AdInterstitialAdUnitId];
```

---

####Methods

* To get instance
```objective-c
+ (instancetype)sharedInstance;
```

* To initialize ad
```objective-c
- (void)initAd:(NSString *)adUnitId;
```
    
```objective-c
- (void)initAd:(NSString *)adUnitId intervalTime:(NSInteger)intervalTime skipCount:(NSInteger)skipCount;
```

* To load ad
```objective-c
- (void)loadAd:(NSString *)adUnitId;
```

* To display ad
```objective-c
- (void)showAd:(NSString *)adUnitId ;
```

* To hide ad
```objective-c
- (void)hideAd;
```

---

####Events

* Finished initialization
```objective-c
- (void)finishInitAdFSAdInterstitial:(FSAdInterstitialAdLoader *)sender;
```

* Failed initialization
```objective-c
- (void)failedInitAdFSAdInterstitial:(FSAdInterstitialAdLoader *)sender error:(FSError *)error;
```

* Failed to send ad request
```objective-c
- (void)failedSendAdRequestFSAdInterstitial:(FSAdInterstitialAdLoader *)sender error:(FSError *)error;
```

* Received ad response
```objective-c
- (void)finishedResponseAdRequestFSAdInterstitial:(FSAdInterstitialAdLoader *)sender;
```

* Failed to receive response
```objective-c
- (void)failedResponseAdRequestFSAdInterstitial:(FSAdInterstitialAdLoader *)sender error:(FSError *)error;
```

* Receive empty response
```objective-c
- (void)emptyAdResponseAdRequestFSAdInterstitial:(FSAdInterstitialAdLoader *)sender;
```

* Succeeded creation
```objective-c
- (void)finishedAdCreateFSAdInterstitial:(FSAdInterstitialAdLoader *)sender ;
```

* Failed creation
```objective-c
- (void)failedAdCreateFSAdInterstitial:(FSAdInterstitialAdLoader *)sender error:(FSError *)error;
```

* Ad clicked and sent click successfully
```objective-c
- (void)finishedAdClickFSAdInterstitial:(FSAdInterstitialAdLoader *)adView;
```

* Failed to send click
```objective-c
- (void)failedAdClickFSAdInterstitial:(FSAdInterstitialAdLoader *)adView error:(FSError *)error;
```

* Skipped displaying ad #if skip count specified
```objective-c
- (void)skipAdCreateFSAdInterstitial:(FSAdInterstitialAdLoader *)adLoader;
```

* Ad unit hidden
```objective-c
- (void)hideFSAdInterstitial:(FSAdInterstitialAdLoader *)adLoader;
```



