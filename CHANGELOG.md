## 13.2.0

* Consumes native NetkiSDK 13.2.0 on both platforms
* The SDK can record where a verification took place when location is enabled for the business; it asks once at the start, and declining never interrupts the flow. A value supplied through `setLocation` is used instead and nothing is asked
* `ErrorType.CAMERA_PERMISSION_DENIED` reports a refused camera, which previously arrived as a null error type
* iOS resolves NetkiSDK from the `onboardid-pod` artifact repository by tag; the host `Podfile` needs `pod 'NetkiSDK', :git => 'https://github.com/netkicorp/onboardid-pod.git', :tag => '13.2.0'` inside its `Runner` target
* Android hosts inherit `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` through manifest merge; both can be removed with `tools:node="remove"`

## 13.1.0

* Consumes native NetkiSDK 13.1.0 on both platforms
* The `post_install` hook forcing `BUILD_LIBRARY_FOR_DISTRIBUTION` on `NFCPassportReader` is no longer required and has been removed from the example Podfile
* Resolves NetkiSDK from Netki's own spec source in addition to CocoaPods Trunk

## 13.0.3

* Consumes native NetkiSDK 13.0.3 on both platforms
* Auto-capture now counts down 3-2-1 before the shutter instead of firing the instant the document is framed, and the countdown is called off if the document drifts out of frame
* iOS no longer auto-captures an ID that is hanging outside the visible camera preview

## 13.0.1

* Consumes native NetkiSDK 13.0.1 on iOS and 13.0.0 on Android (Android from Maven Central, iOS from CocoaPods trunk)
* On-device ID document recognition and screen-capture fraud detection are reported to the backend; neither surfaces anything in the UI, and both are controlled per country by the backend

## 12.1.0

* First public release to pub.dev
* Consumes native NetkiSDK 12.1.0 (Android from Maven Central, iOS from CocoaPods trunk)

## 12.0.1

* Consumes native NetkiSDK 12.0.1 (Android from Maven Central, iOS from CocoaPods trunk)
* netkicv is bundled into the shipped SDK artifacts — no more `art.myverify.io` Maven repository configuration required on consumer apps
* iOS bridge updated for `getIdentificationView` / `getBiometricsView` becoming `throws` in NetkiSDK 12.0.0

## 11.5.0

* Version alignment with SDK ecosystem

## 11.2.0

* Version alignment with SDK ecosystem

## 11.0.0-SNAPSHOT

* Add GitHub Actions for CI/CD
* Initial release of the Flutter bridge for NetkiSDK
* iOS and Android native bridge implementation
* Full identification flow support (document capture, submission)
* Business metadata and identity data support
* UI customization with OnBoardIdTheme
