# iOS App Review checklist

Numbers are sections of Apple's [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
Apple changes the rules often: when an item looks out of date, check the current guideline text before reporting.

**(scan)** items can be found in the project. **(console)** items live in App Store Connect or need a person.
Skip items that do not apply to the app (no accounts, no purchases, and so on) and say which you skipped.

## Completeness and metadata

- (scan) 2.1 No placeholder text, lorem ipsum, "TODO", test or staging URLs, or "coming soon" screens in Release
  builds. Debug-only code sits behind `#if DEBUG`.
- (scan) 2.1 The app does not crash at launch or on a main flow; force unwraps on network or file data and
  `fatalError` in reachable paths are worth a look.
- (console) 2.1 Demo account and review notes in App Review Information when any feature needs sign-in.
- (console) 2.3 Screenshots come from this build and show the app in use; name, subtitle and description claim
  only what the app does; no other platform's names (Android, Google Play) in the listing.
- (console) 2.3.6 The age rating questionnaire is answered for the current rating system and matches the content.
- (scan) 2.5.1 Only public APIs; no private frameworks or selectors.
- (scan) 4.2 More than a wrapped website: a `WKWebView` that only loads one site is a minimum-functionality risk.

## Privacy

- (scan) 5.1.1 Every permission the code requests has a specific purpose string in `Info.plist`
  (`NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription`, `NSLocationWhenInUseUsageDescription`,
  `NSMicrophoneUsageDescription`, `NSContactsUsageDescription`, ...). Generic text like "needs access" is weak.
- (scan) 5.1.1 Permissions are asked when the feature needs them, not all at launch, and the app works (or
  explains) when the user says no.
- (scan) 5.1.1 A `PrivacyInfo.xcprivacy` exists and declares every required-reason API the app and its SDKs use
  (`UserDefaults`, file timestamps, system boot time, disk space, active keyboards). Third-party SDKs on Apple's
  list ship their own manifest and signature.
- (scan) 5.1.1 A privacy policy link opens from inside the app.
- (scan) 5.1.1(v) If the app creates accounts, it offers account deletion inside the app, not only by email or
  a website form.
- (scan) 5.1.2 If the app tracks users across apps or sites, it calls `ATTrackingManager.requestTrackingAuthorization`
  before tracking and has `NSUserTrackingUsageDescription`.
- (scan) 5.1.2(i) If personal data (photos, voice, text) goes to a third-party AI service, the app says so and asks
  for consent before the first upload.
- (console) 5.1 App Privacy answers ("nutrition labels") match what the app and every SDK collect, including data
  sent to third parties.

## Sign-in

- (scan) 4.8 If the app offers third-party social login (Google, Facebook, ...) as the main sign-in, it also
  offers Sign in with Apple or another login that meets 4.8.
- (scan) 5.1.1 Features that do not need an account do not force sign-in.

## Payments

- (scan) 3.1.1 Digital content and features are sold only through In-App Purchase; no external payment links or
  buttons for them unless the app uses an Apple-approved entitlement for its storefront.
- (scan) 3.1.1 A Restore Purchases control exists for non-consumables and subscriptions.
- (scan) 3.1.2 The subscription screen shows the billed price and period most clearly, says it renews
  automatically, and links Terms of Use (EULA) and the Privacy Policy. A free trial is shown only when the
  product has an introductory offer.
- (scan) 3.1.2 The paywall can be closed, unless the app has no free function at all and says so.
- (console) 3.1.2 The description or the EULA field links the Terms of Use; products are in "Ready to Submit" and
  attached to this version; the reviewer can reach them.

## Content and safety

- (scan) 1.2 User-generated content has a way to report content, block users, and filter objectionable material,
  plus published contact information.
- (scan) 1.3 Kids Category apps have no third-party analytics or ads and a parental gate before links or
  purchases.
- (scan) 1.4 Health, medical or dosage claims carry a disclaimer and do not promise diagnosis.
- (scan) 5.3 Gambling, contests or sweepstakes follow the local rules and state that Apple is not a sponsor.

## Accessibility and design

- (scan) Text uses Dynamic Type styles or scales with the user's text size.
- (scan) Icon-only buttons have accessibility labels.
- (scan) 4.0 The app supports the device sizes it declares (iPad layouts when iPad is enabled).

## Build

- (console) The build uses the minimum Xcode and iOS SDK version Apple currently requires for uploads.
- (scan) Export compliance: `ITSAppUsesNonExemptEncryption` is set in `Info.plist` so the question is not asked on
  every upload.
