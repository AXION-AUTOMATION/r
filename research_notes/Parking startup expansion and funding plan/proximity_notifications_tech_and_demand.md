# Proximity / Location-Triggered Notifications Near an Outlet Mall: Technical Feasibility and Consumer Demand (as of Nov 2026)

Context: the founder wants a "business-side app with an NFC token with a huge radius that automatically sends an app notification to anyone in a decent vicinity of the outlets regarding parking, deals etc." Target: outlet malls such as Orlando International Premium Outlets (Simon Property Group). US focus. Vendor statistics are flagged; older data is labeled with its year.

## 1. NFC: real-world read range, and can NFC broadcast to phones at a distance?

### Takeaway
No. NFC is a tap technology that works over centimeters. The NFC Forum's own 2025 spec (Release 15) raised the operating range only from about 0.5 cm to up to 2 cm, and the general "typical" figure is under 4 cm. An "NFC token with a huge radius" does not exist. NFC can only start an interaction when a shopper deliberately taps a tag, for example a "tap here for parking info" sign that opens a web page or app.

### Cited Findings
- The NFC Forum describes NFC as operating "over a much shorter range (typically less than 4 cm)" — [NFC Forum: What is NFC](https://nfc-forum.org/what-is-nfc)
- NFC Release 15 (announced June 2025) extends the operating range "from about 0.5 cm to up to 2 cm", a fourfold increase — [NFC Forum Release 15 announcement](https://nfc-forum.org/news/2025-06-nfc-forum-announces-nfc-release-15/); [NFC Forum: Release 15 what/why/how](https://nfc-forum.org/news/2025-06-nfc-release-15-the-what-why-and-how/); [eeNews Europe](https://www.eenewseurope.com/en/nfc-release-15-extends-range-to-grow-use-cases); [heise](https://heise.de/-10451073)
- In January 2026 NFC World reported NFC Forum executive director Mike McCamon saying contactless transactions from "three or four centimetres" will "soon" be possible. This is a forward-looking statement, not a published spec — [NFC Forum coverage (NFC World)](https://nfc-forum.org/coverage/nfc-forum-to-increase-transaction-range-from-2cm-to-three-or-four-centimetres)
- Wikipedia's general description: NFC works over a distance of 4 cm (1.6 in) or less — [Wikipedia: Near-field communication](https://www.wikipedia.org/wiki/NFC_tag)
- Apple Wallet passes have a separate `NFC` key for the payload a device passes to an Apple Pay terminal. In Wallet, NFC means tap-at-terminal, not broadcast — [Apple: Pass object](https://developer.apple.com/documentation/walletpasses/pass.md)

### Inferences
- Even the most generous projected range (3–4 cm) is about 10,000x too short for "a decent vicinity of the outlets" (hundreds of meters). NFC is the wrong physics for broadcast. It is passive or induction-coupled and needs the user to bring the phone to the tag.
- Realistic NFC use cases for this startup: NFC tags or stickers on parking signs, entrances, or tables that open a parking-status web page, an App Clip (iOS), or an Instant-App-style web flow when tapped. That is opt-in and user-initiated, not automatic.
- What the founder probably means by "NFC with a huge radius" maps onto (a) BLE beacons (tens of meters), (b) OS geofencing inside an installed app (100 m and up), (c) Wallet-pass location relevance, or (d) geofenced mobile advertising. All are covered below.

### Gaps
- I did not read the normative NFC Release 15 spec text, which is member-only or paid. The 2 cm figure comes from NFC Forum press and FAQ materials.
- I did not fetch Apple's App Clip invocation documentation, which states that NFC tags can launch App Clips. Verify on developer.apple.com before relying on it.

## 2. Bluetooth Low Energy beacons (iBeacon / Eddystone): range, no-app notifications, Google Nearby status, iOS behavior, cost

### Takeaway
BLE beacons reach meters to tens of meters, not a whole mall plus parking lots, and since December 6, 2018 they cannot notify phones that lack an app or pass. Google killed the only no-app channel (Android Nearby Notifications) because of spam, and I found no 2024–2026 replacement. On iOS, beacon detection runs only inside an installed app that has location permission, or through an installed Apple Wallet pass that lists beacon UUIDs. Hardware is cheap ($5–$30 per unit). Labor, battery replacement and app adoption are the real costs.

### Cited Findings
**Range**
- Wikipedia (iBeacon): standard beacons have an approximate range of 70 m, and long-range beacons up to 450 m (best-case, open-air figures) — [Wikipedia: iBeacon](https://en.wikipedia.org/wiki/IBeacon)
- Vendor guides give much shorter practical ranges: a typical operating range of about 2–5 m depending on transmit power, and up to about 30 m "without any physical obstructions". Range trades off against battery life (vendor sources, rough guides) — [Novel Bits: guide to beacons](https://novelbits.io/what-is-a-beacon-guide-to-bluetooth-beacon-technology/); [Wiliot: Bluetooth beacon](https://wiliot.com/bluetooth-beacon); [BeaconZone: range](https://www.beaconzone.co.uk/blog/category/range/)
- With multiple beacons per room, trilateration can estimate position to about 2 m (vendor) — [Novel Bits](https://novelbits.io/what-is-a-beacon-guide-to-bluetooth-beacon-technology/)

**No-app notifications: Google Nearby Notifications shut down**
- Google announced on Oct 25, 2018 that it would discontinue Android Nearby Notifications, the beacon-to-phone alerts that needed no app, effective Dec 6, 2018. It cited "a significant increase in locally irrelevant and spammy notifications" — [Android Developers Blog (Oct 2018)](https://android-developers.googleblog.com/2018/10/discontinuing-support-for-android.html?hl=pt_BR); [9to5Google](https://9to5google.com/2018/10/25/google-killing-location-notifications/); [TechSpot](https://www.techspot.com/news/77127-google-shutting-down-android-nearby-notifications-due-excess.html); [IBTimes](https://ibtimes.com/google-will-discontinue-nearby-notifications-feature-android-devices-2727800)
- After the shutdown, Google said developers could still deliver similar proximity experiences, but only through their own apps (Proximity Beacon API). Coverage described this as no longer a system-level function — [GSMArena](https://gsmarena.com/google_discontinues_androids_nearby_notifications_feature_-news-33916.php); [PhoneScoop](https://www.phonescoop.com/articles/article.php?a=21334)
- VentureBeat (2018), "why Android Nearby, iBeacons and Eddystone failed to gain traction": deployment needs a lot of planning and testing, and beacons tend to be spammy — [VentureBeat](https://venturebeat.com/ai/why-android-nearby-ibeacons-and-eddystone-failed-to-gain-traction)

**iOS behavior**
- iOS beacon region monitoring (`CLBeaconRegion`) is started by the app's own code, and the enter/exit callbacks go to that app, which then posts a local notification. Example from an Estimote tutorial — [Estimote: background monitoring tutorial](https://developer.estimote.com/ibeacon/tutorial/part-2-background-monitoring/)
- Apple's (legacy) Location Awareness guide: the system doesn't wake an app for region notifications if Background App Refresh is disabled globally or for that app — [Apple: Region Monitoring and iBeacon](https://developer.apple.com/Library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/RegionMonitoring/RegionMonitoring.html)
- Developers report background beacon detection delays of "a few seconds to 20 minutes" on some iPads on battery — [Apple Developer Forums thread 739636](https://developer.apple.com/forums/thread/739636)
- The one no-app iOS path is Apple Wallet. An installed pass can list up to ten iBeacon UUIDs and is shown on the Lock Screen when the device comes near one. The pass must already be installed — [Apple: Showing a Pass on the Lock Screen](https://developer.apple.com/documentation/walletpasses/showing-a-pass-on-the-lock-screen.md); [Airship: Location-Based Pass Alerts](https://www.airship.com/docs/guides/wallet/user-guide/notifications/triggers/)

**Cost**
- Wikipedia (2014 figure): beacons cost from about $5 to more than $30 per device — [Wikipedia: BLE beacon](https://en.wikipedia.com/wiki/Bluetooth_Low_Energy_beacon)
- Vendor (BeaconZone): coin-cell beacons cost about $10, larger-battery or sensor beacons $30 or more. Battery life ranges from 1 to 48 months, and battery-replacement labor usually dominates total cost of ownership (vendor with an interest in selling larger-battery units) — [BeaconZone: iBeacon cost](https://www.beaconzone.co.uk/blog/category/ibeacon/page/2/); [BeaconZone: battery use](https://www.beaconzone.co.uk/blog/category/batteryuse/)
- Consultancy Twocanoes lists "hidden costs" of iBeacon deployments: setup, deployment and maintenance, beyond hardware — [Twocanoes: five hidden costs](https://twocanoes.com/five-hidden-costs-of-ibeacon-deployments)
- CIO.com, "6 things marketers need to know about beacons": the app-install dependency is a key limitation — [CIO](https://www.cio.com/article/240362/6-things-marketers-need-to-know-about-beacons.html)

### Inferences
- Covering an outlet center's parking lots (Orlando International Premium Outlets is an open-air center with large surface lots) with beacons would take dozens to hundreds of units, landlord permission to mount them, and ongoing battery maintenance. Even then they reach only shoppers who already installed the startup's (or Simon's) app or Wallet pass.
- For "anyone in a decent vicinity", beacons give no advantage over plain GPS/Wi-Fi geofencing in an app (section 3). Geofencing needs no hardware and works at the 100 m+ scale that matters for "approaching the mall / looking for parking". Beacons only add value for fine-grained indoor or in-lot zones.

### Gaps
- I found no Google replacement for system-level no-app beacon notifications in 2024–2026. The current status of Google's Proximity Beacon API and Nearby Messages API (reportedly deprecated after 2018) was not verified in this session.
- I found no current (2025–2026) independent data on beacon deployment costs per mall. Figures are vendor or older.

## 3. OS geofencing: limits, permissions, and how many users grant background ("Always") location

### Takeaway
Geofencing is the technically correct way to "notify people near the outlets", but only for users who installed the app and granted background location. iOS caps an app at 20 monitored regions/conditions and Android at 100 geofences per app. Android recommends at least a 100–150 m radius and alerts can lag about 2–6 minutes. The binding constraint is permission: historical data shows only about 10–20% of iOS users grant "Always" location (pre-2020 data), and iOS 13 cut background location data by about 68% (vendor estimate, 2020). I found no current (2024–2026) public figure.

### Cited Findings
**iOS (Core Location)**
- Apple (current docs): "Core Location prevents any single app from monitoring more than 20 conditions of any type simultaneously." — [Apple: Monitoring the user's proximity to geographic regions](https://developer.apple.com/documentation/corelocation/monitoring-the-user-s-proximity-to-geographic-regions.md)
- Apple: "If an iOS app isn't running when a condition is satisfied, the system tries to launch it." Monitoring works only after the user unlocks the device following a reboot. Apple's example uses a 200 m radius with `CLMonitor` / `CLCircularGeographicCondition` (iOS 17+ API) — [Apple: same page](https://developer.apple.com/documentation/corelocation/monitoring-the-user-s-proximity-to-geographic-regions.md)
- The Reminders app is Apple's own example of location-triggered notifications (arrive/leave a place) — [Apple: same page](https://developer.apple.com/documentation/corelocation/monitoring-the-user-s-proximity-to-geographic-regions.md)

**Android (Google Play services Geofencing API)**
- Limit: "100 per app, per device user." Requires `ACCESS_FINE_LOCATION` plus `ACCESS_BACKGROUND_LOCATION` for apps targeting Android 10 (API 29) or higher — [Android Developers: Create and monitor geofences](https://developer.android.com/develop/sensors-and-location/location/geofencing)
- Recommended minimum radius is 100–150 m. Wi-Fi location accuracy is about 20–50 m, and without Wi-Fi it can degrade to "several hundred meters to several kilometers" — [Android Developers](https://developer.android.com/develop/sensors-and-location/location/geofencing)
- Latency: "Usually the latency is less than 2 minutes". With Android 8+ background location limits it is about 2–3 minutes on average, and up to 6 minutes if the device has been stationary — [Android Developers](https://developer.android.com/develop/sensors-and-location/location/geofencing)
- Google recommends the DWELL transition (fire only after loitering) to reduce "alert spam" from people driving past a geofence. Geofences must be re-registered after reboot or reinstall — [Android Developers](https://developer.android.com/develop/sensors-and-location/location/geofencing)

**Share of users granting background / "Always" location (all older data)**
- Localytics (2019, pre-iOS 13): only 10.8% of iOS users chose "Always", 32.4% "When in Use", and 13% denied (vendor) — [Localytics/Upland: iOS 13 location permissions](https://uplandsoftware.com/localytics/?p=1491)
- iOS 13 (Sept 2019) removed "Always Allow" from the initial prompt and added periodic reminders showing users their background location use — [Localytics/Upland](https://uplandsoftware.com/localytics/?p=1491); [MacRumors (Dec 2019): Apple responds to WSJ on location reminders](https://www.macrumors.com/2019/12/31/apple-responds-to-wsj-ios-13-location-report/)
- Location Sciences (Jan 2020) reported a 68% decrease in background location data after iOS 13 (vendor estimate, not an Apple statistic) — [MacRumors (Jan 2020)](https://www.macrumors.com/2020/01/24/apple-ios-13-location-privacy-controls-work/); [MarTech](https://martech.org/theres-been-a-nearly-70-decline-in-always-on-location-data-since-ios-13-rollout/)
- Apple (WWDC, iOS 11 era, ~2017): about 21% of location-using apps were set to "Always". This measures apps, not users — [Future of Privacy Forum: Location Controls in iOS 11](https://fpf.org/?p=19938)
- Foursquare (iOS 14.5 era, ~2021, vendor experiment): among users shown its new prompt flow, an additional 22% opted into "Always" and 13% denied entirely — [Foursquare: iOS 14.5 permissions](https://foursquare.com/article/ios-14-heres-how-the-new-privacy-permissions-could-impact-apps/)

### Inferences
- The 20-region iOS cap is not a problem for a few outlet centers: one or two geofences per center, rotated server-side. The 100 m+ minimum radius is fine for "approaching the outlets". It does not reliably tell parking lot A from lot B.
- Funnel math (illustrative, using the older figures above): installed the app → granted push (~50% iOS, section 4) → granted Always location (~10–25%, pre-2021 data) → actually near the mall that day. The share of a mall's visitors reachable by an automatic geofenced push from a new startup app is likely in the low single digits or below unless the app is already widely installed. This is an inference; no direct measurement was found.
- Android's documented 2–6 minute lag is acceptable for "parking is filling up" alerts but not for turn-by-turn "spot open now" alerts.
- Apple and Google each review apps requesting background location. This is not verified in this session. App Store review and the Google Play background-location declaration likely require a clear user-facing feature justification.

### Gaps
- No current (2024–2026) public statistic on the share of US users granting iOS "Always" or Android background location. All figures are 2017–2021 and vendor-sourced.
- The current Apple doc I fetched does not restate the authorization level required for region monitoring. "Always" authorization is widely documented elsewhere but was not verified verbatim this session.
- Google Play's background-location policy declaration requirements were not fetched.

## 4. Push opt-in rates, engagement with retail and location-triggered push, and notification fatigue

### Takeaway
About half of iOS users and about 60% of Android users opt into push for a typical app, with Android falling since Android 13 required opt-in (2024 data, Airship). Median direct-open rates are only about 3% on both platforms, and retail push CTR is about 3–4% (vendor data). Location context historically raised engagement a lot (45% vs 9% in a 2014 beacon study). But sending more than one proximity message per visit hurt app usage, and 8–28% of consumers report deleting apps over excessive notifications. Relevance and frequency caps decide whether this works.

### Cited Findings
**Opt-in rates**
- Airship 2025 benchmark report (data Jan–Dec 2024; apps with ≥1,000 active users; more than 9 billion app users across thousands of apps in 13 verticals; vendor). Values below were read from the report's year-over-year chart via PDF text extraction, so they are approximate:
  - iOS median opt-in was about 49% in both 2023 and 2024 ("iOS opt-in rates remained steady"). Top decile about 74%, bottom decile about 27%.
  - Android median opt-in fell from about 71% (2023) to about 60% (2024). Top decile fell from 88% to about 80%, bottom decile from about 42% to about 37%. Airship: "Android opt-in rates dropped significantly across all percentiles" because Android 13+ now requires user consent.
  - Customers opted into push make 13% more purchases than opted-out customers (Airship claim). Onboarding campaigns can lift opt-in "as high as 40% above their category average".
  — [Airship 2025 Push Notification Benchmarks PDF](https://growth.airship.com/rs/313-QPJ-195/images/Airship-2025-Push-Notification-Benchmarks-EN.pdf?version=0); [Airship 2025 report page](https://airship.com/resources/benchmark-report/mobile-app-push-notification-benchmarks-for-2025)
- Airship has published a 2026 edition, but its figures are gated behind a form and were not retrieved — [Airship 2026 benchmarks landing page](https://www.airship.com/resources/mobile-app-push-notification-benchmarks-2026/)
- Batch (2025, about 10,000 apps and websites, vendor): Android opt-in fell from 85% to 67% in one year after Android 13 — [Batch benchmark](https://batch.com/blog/case-studies/benchmark-notifications-push-crm-mobile)
- Pushwoosh (published Aug 14, 2025; 600+ apps, 20+ industries, vendor): opt-in is higher on Android than iOS in every industry except Rewards & Loyalty. For e-commerce and retail, iOS opt-in is "slightly more than half" of users. Overall opt-in ranges from 23% to 92% depending on platform and industry — [Pushwoosh push benchmarks](https://www.pushwoosh.com/blog/push-notification-benchmarks/)

**Engagement / click rates**
- Airship (2024 data): median direct-open rate about 3.4% on Android and about 3.1% on iOS, flat from 2023 to 2024. Top decile about 10.7% on Android and about 8.0% on iOS, down from 8.6% on iOS. Airship says the drop for high performers "could signify that users may be experiencing notification fatigue" (vendor; chart values approximate) — [Airship 2025 PDF](https://growth.airship.com/rs/313-QPJ-195/images/Airship-2025-Push-Notification-Benchmarks-EN.pdf?version=0)
- Airship's retail vertical chart shows about 8.1% (Android) and 5.4% (iOS) direct-open values. These appear to be the high-percentile marker, and the mapping is uncertain from text extraction. The retail chart for average monthly pushes per user shows about 34 (iOS) and 27 (Android) — [Airship 2025 PDF](https://growth.airship.com/rs/313-QPJ-195/images/Airship-2025-Push-Notification-Benchmarks-EN.pdf?version=0)
- Pushwoosh e-commerce and retail push CTR: 3.05% iOS, 3.78% Android (Q4 2024–Q2 2025, recipient-weighted, excluding silent and transactional pushes; vendor) — [Pushwoosh](https://www.pushwoosh.com/blog/push-notification-benchmarks/)

**Location-triggered engagement (old, vendor data)**
- inMarket beacon study (Aug 2014; 100,000 app users; Safeway and Giant Eagle; vendor):
  - Shoppers interacted with location-based beacon notifications 45% of the time, versus 9% for pushes without location context.
  - Sending more than one beacon push per store visit caused a "313% drop in app usage". The statistic is as reported, and a 313% drop is mathematically odd, so treat it as a directional "large drop".
  - Branded pushes made shoppers 7.5x more likely to seek out the brand.
  — [Digiday: Retail marketers, quit annoying people with beacons](https://digiday.com/marketing/retail-marketers-quit-annoying-people-beacons)
- Shopkick beacon results (c. 2014) suggested shoppers care about promotions, not information — [Retail Dive / Mobile Commerce Daily](https://www.retaildive.com/ex/mobilecommercedaily/shopkicks-beacon-results-suggest-shoppers-care-about-promotions-not-information)

**Fatigue / opt-out / uninstall**
- YouGov (June 2021, 1,167 US adults): when notifications are too frequent, most change settings, 39% turn off notifications entirely, and 8% delete the app — [YouGov: How consumers feel about push notifications 2021](https://yougov.com/en-us/articles/36287-how-consumers-feel-about-push-notifications-2021)
- CleverTap survey (vendor; date not confirmed): 28% of people uninstalled apps because of too many ads and notifications — [CleverTap: uninstall apps](https://clevertap.com/blog/uninstall-apps/)
- Localytics (2017, US): 46% would disable push after 2–5 notifications a week, and 32% would stop using an app altogether at 6–10 a week (vendor) — [MarketingProfs (2018)](https://www.marketingprofs.com/charts/2018/33486/how-many-mobile-push-notifications-are-too-many); [Statista](https://statista.com/statistics/826768/volume-push-notifications-prompt-smartphone-users-stop-using-app)
- Braze (vendor): 25% of users who opted out did so because they received too many pushes — [Braze: Don't Push Me](https://www.braze.com/blog/opt-out-of-push-notifications-why-users-do-it/)
- Statista: US users' reactions to too many push notifications — [Statista](https://statista.com/statistics/1242709/us-too-many-push-notifications-users-reaction)
- Fast Company (2019), "People really, really hate push notifications" — [Fast Company](https://www.fastcompany.com/90399157/people-really-really-hate-push-notifications)

### Inferences
- A truly useful, time-sensitive parking message ("Lot B full; overflow open; 3 min walk") is closer to a transactional or utility notification than to marketing. Utility verticals such as travel and utility apps show the highest direct-open rates in Airship's data. Mixing in "deals" spam risks pushing the app toward fatigue and opt-out.
- One proximity message per visit is the safe ceiling suggested by the inMarket finding. Use dwell-based triggering, not pass-by triggering.

### Gaps
- No 2024–2026 benchmark specific to location-triggered push engagement was found. The 45%-vs-9% figure is from 2014, a beacon vendor, and grocery.
- Exact Airship 2026 figures (gated) and exact Airship retail-vertical percentiles were not retrieved.
- Neither CleverTap's uninstall-survey date nor its sample was confirmed.

## 5. Alternatives that reach shoppers without the startup's own app

### Takeaway
No mainstream channel lets a third party push to arbitrary nearby phones without prior opt-in. The realistic no-new-app options are:
- **Wallet passes.** An Apple or Google Wallet pass with up to 10 locations shows on the lock screen or as a "nearby" notification about 100–150 m from those locations, but only after the shopper adds the pass.
- **App Clips (iOS).** Launched by tap, scan or a Maps place card, they can send notifications for up to 8 hours after each launch.
- **Geofenced programmatic ads.** These appear inside other apps (about $5–15 CPM, monthly minimums), not as notifications.
- **SMS.** Requires consent (legal detail covered elsewhere).
- **Simon's own channels.** The Simon app, Simon+ loyalty (launched Nov 2025), Wi-Fi, Simon Media Network (launched Aug 2026), and the existing MyPark parking-reservation partner at Orlando International Premium Outlets.

### Cited Findings
**Apple Wallet passes (location relevance)**
- Current Apple docs (©2026): "A pass can be relevant on a date, at a location, or both". There is a `locations` array (each with optional `relevantText`), with "only 10 relevant locations" per pass. Coupons, store cards and generic passes "must provide locations" if they include other relevance info. Up to ten iBeacon UUIDs are allowed via `beacons` — [Apple: Showing a Pass on the Lock Screen](https://developer.apple.com/documentation/walletpasses/showing-a-pass-on-the-lock-screen.md); [Apple: Pass object](https://developer.apple.com/documentation/walletpasses/pass.md)
- Relevance radius is set by the platform per pass type: coupons appear around 100 m, boarding passes around 1,000 m. "The user must have already installed the pass for the trigger to function." Airship's Adaptive Link product can hold up to 10,000 locations and serves the 10 nearest (vendor) — [Airship: Location-Based Pass Alerts](https://www.airship.com/docs/guides/wallet/user-guide/notifications/triggers/)
- iOS 18 change, dates only: `relevantDate` is listed as available only through iOS 18.0, and the new `relevantDates` array starts at iOS 18.0. An Apple engineer stated on the forums that `relevantDate` is deprecated. Apple's lock-screen article still shows `relevantDate`, so the docs are inconsistent — [Apple: relevantDates](https://developer.apple.com/documentation/walletpasses/pass/relevantdates-data.dictionary.md); [Apple: PKPass.relevantDate](https://developer.apple.com/documentation/passkit/pkpass/relevantdate.md); [Apple Developer Forums thread 769951](https://developer.apple.com/forums/thread/769951)
- Developers report that after iOS 18.1.1, lock-screen pass notifications show "Nearby" instead of departure time — [Apple Developer Forums thread 769951](https://developer.apple.com/forums/thread/769951)
- No source found indicating location-based relevance itself was removed in iOS 17, 18 or 26. Apple's 2026 docs still document it — [Apple: Showing a Pass on the Lock Screen](https://developer.apple.com/documentation/walletpasses/showing-a-pass-on-the-lock-screen.md)

**Google Wallet**
- Google's Wallet release notes say "Nearby Passes Geofence Notifications" are available for all regular pass types. Up to 10 merchant locations per class and per object — [Google Wallet release notes](https://developers.google.com/pay-wallet/products/wallet/docs/release-notes); [Google Wallet: Trigger push notifications (loyalty)](https://developers.google.com/wallet/retail/loyalty-cards/use-cases/trigger-push-notifications)
- Android Authority (2025) reported Google rolling out "Nearby pass" geofence notifications in Wallet — [Android Authority](https://www.androidauthority.com/google-wallet-nearby-pass-rollout-3607222); [Android Authority (earlier)](https://www.androidauthority.com/google-wallet-nearby-notifications-3499481)
- Third-party wallet-platform docs (vendors; some possibly outdated, and one earlier said geofenced notifications were "temporarily unavailable"):
  - Triggers fire within about 150 m.
  - Users need notifications on and precise, always-on location granted to Google Wallet.
  - Notifications are capped at about 4 per day.
  - Google controls the copy: it is "static and cannot be edited".
  — [Vibes: Geolocation-triggered notifications](https://developer-platform.vibes.com/docs/geolocation-triggered-notifications); [Splio: geofenced messages](https://helpcenter.splio.com/kb/guide/en/geofenced-messages-5y55KPdMRZ/Steps/3381904)
- Google's Add Message API allows at most 3 notification-triggering messages per pass per 24 hours. This applies to messages, not geofence alerts — [Google Wallet: Trigger push notifications (generic)](https://developers.google.com/wallet/generic/use-cases/trigger-push-notifications)

**Apple App Clips**
- An App Clip can "schedule or receive notifications for up to 8 hours after each launch". This ephemeral permission is "enabled by default", but users can disable it on the App Clip card. Longer-lived notifications need explicit permission — [Apple: Enabling notifications in App Clips](https://developer.apple.com/documentation/appclip/enabling-notifications-in-app-clips.md)
- Advanced App Clip experiences can be associated with a place in Apple Maps, which is needed to launch from Maps. Place association "doesn't guarantee inclusion in Apple Maps" — [App Store Connect Help: advanced App Clip experience](https://developer.apple.com/help/app-store-connect/offer-app-clip-experiences/offer-an-advanced-app-clip-experience); [Apple Developer Forums thread 763132](https://developer.apple.com/forums/thread/763132)
- Forum answers: App Clip experiences "are not triggered by location". The only location link is the Maps place. Local experiences don't appear in location-based suggestions or Maps. Many developers report the Maps button failing to appear (forum reports, not official) — [Apple Developer Forums thread 676610](https://developer.apple.com/forums/thread/676610); [thread 733629](https://developer.apple.com/forums/thread/733629); [thread 771224](https://developer.apple.com/forums/thread/771224)

**Geofenced mobile advertising (ad networks)**
- Vendor and agency pricing guides cluster around $3.50–$15 CPM for geofenced mobile display, about $15–$25 for video, and $20–$50 for CTV. Managed providers typically require monthly minimums of about $850–$2,400 (one agency lists $1,495 a month). These are vendor-published figures; no independent 2025–2026 benchmark was found — [GroundTruth: How much does geofencing cost](https://www.groundtruth.com/faq/how-much-does-geofencing-cost/); [WebFX geofencing pricing](https://www.webfx.com/digital-advertising/pricing/geofencing-cost/); [SafeGraph: geofencing marketing](https://www.safegraph.com/blog/geofencing-marketing/); [Propellant Media](https://propellant.media/?p=8161)

**Mall's own channels (Simon)**
- The Simon app ("SIMON: Malls, Mills & Outlets") is live on the App Store, describing loyalty rewards, store finder and maps for "215 Simon Malls, Simon Mills, or Simon Premium Outlets" — [App Store: SIMON](https://apps.apple.com/us/app/-/id395128180)
- Simon launched Simon+ on Nov 12, 2025, an omnichannel loyalty program across its malls, Premium Outlets and ShopSimon. It replaced Mall Insider, VIP Shopper Club and ShopSimon Rewards, and had 500+ participating retailers at launch. No member count was published — [Simon press release](https://investors.simon.com/news-releases/news-release-details/simonr-debuts-simontm-new-loyalty-program-connecting-retailers); [Chain Store Age](https://chainstoreage.com/simon-debuts-simon-omnichannel-loyalty-program); [Retail TouchPoints](https://www.retailtouchpoints.com/news/mall-operator-simon-adds-omnichannel-multi-retailer-loyalty-program/155456/)
- Simon–MyPark partnership (announced May 2018): shoppers reserve parking spaces in the MyPark app. It expanded to Orlando International Premium Outlets, Orlando Vineland Premium Outlets, The Florida Mall, Dadeland, Mall of Georgia (Dec 2018: first 30 min free, then $5/hr) and King of Prussia (Nov 2019) — [Simon press release via Benzinga (May 2018)](https://www.benzinga.com/node/11741529); [Attractions Magazine (Orlando)](https://attractionsmagazine.com/self-parking-app-mypark-orlando/); [Gwinnett Citizen](https://gwinnettcitizen.com/?p=8949); [MONTCO.Today](https://montco.today/2019/11/new-app-helps-reduce-parking-stress-during-holiday-shopping-at-king-of-prussia-mall/)
- Simon Wi-Fi users consent to geolocation use. The terms cover "security and traffic-counting purposes" and allow advertising based on physical presence at a center or a location within it — [Digiday (Sept 2, 2026)](https://digiday.com/media/location-data-fuels-mall-giant-simons-new-pitch-to-advertisers/)

**SMS**
- Not researched here; consent and TCPA issues are covered in a separate legal note.

### Inferences
- The closest legitimate version of the founder's idea without a standalone consumer app:
  1. Signage with a QR code or NFC tag at parking entrances that opens an App Clip (iOS) or web page.
  2. An "add to Wallet" parking/deals pass carrying the outlet's geo-locations, which reappears on the lock screen or as a "nearby" notice on later visits.
  3. Distributing the alerts through Simon's existing app, Simon+, Wi-Fi portal or Simon Media Network as a B2B data feed, rather than building a competing consumer channel.
- An App Clip's 8-hour ephemeral notification window fits a single shopping trip well ("your lot is filling", "overflow open", "where you parked"). It needs no install and no separate push prompt, but the shopper must first invoke the clip.
- MyPark already operates paid and reserved parking at the exact target property (Orlando International Premium Outlets). The startup should position as complementary (availability AI feeding MyPark, Simon or the Simon app) or expect overlap. MyPark's current status there (2026) was not verified.

### Gaps
- The current (2026) state of MyPark at Orlando International Premium Outlets was not verified; the newest sources found are from 2018–2019.
- Whether Google Wallet geofence notifications are fully available to US users in late 2026 is uncertain (sources conflict).
- No public data on how often lock-screen Wallet location relevance actually triggers or converts.
- Whether Simon's app currently sends geofenced push notifications was not determined.

## 6. Mall/shopping-center app adoption and engagement; proximity-marketing case studies

### Takeaway
Hard data on mall-app adoption is scarce and old. Shoppers broadly use retailer apps: 71–78% have or regularly use one (2017–2023 surveys). Mall-operator apps (Simon, Westfield) still exist but publish no usage numbers, and the operators are pivoting to loyalty programs and retail media networks rather than proximity push. The beacon and proximity-push wave of 2013–2018 largely fizzled: pilots were scaled back, Google shut its no-app channel over spam, and most in-store deployments were wound down by the 2020s. That history is a demand warning for a new proximity-notification app.

### Cited Findings
**Adoption and engagement**
- ICSC (2017): 71% of consumers have at least one retailer app on their phone, and 74% of those access the apps at least once a week. About 80% of people who have mall or shopping-center apps choose to receive notifications about sales, promotions or events while shopping. Note this covers only the self-selected group who already installed a mall app — [ICSC survey: technology and personalization](https://www.icsc.com/news-and-views/icsc-exchange/icsc-survey-technology-and-personalization-drive-the-retail-experience); [Chain Store Age](https://chainstoreage.com/technology/icsc-technology-and-personalization-drive-retail-experience)
- Airship (March 2023, 10-country survey, vendor): 78% of consumers regularly use retailers' mobile apps. 74% use the retailer's app while shopping in store, up from 65% in 2022 — [Airship newsroom (2023)](https://www.airship.com/newsroom/global-survey-shows-more-consumers-turn-to-retailers-mobile-apps-to-streamline-in-store-shopping-experiences-and-score-personalized-offers-and-deals/)
- Westfield US still promotes a "new and improved" iOS/Android app. A third-party aggregator estimates 1M+ downloads (unverified; not a share of shoppers) — [Westfield US App](https://westfield.com/en/united-states/oldorchard/services/westfield-app); [App Store: Westfield](https://apps.apple.com/us/app/id1669685692); [mwm.ai (unverified estimate)](https://mwm.ai/apps/id/1669685692)
- Fortune (2015) covered Westfield's mall parking app (historical precedent for mall parking apps) — [Fortune (Dec 2015)](https://fortune.com/2015/12/13/westfield-mall-parking-app/)
- Brookfield's app found in search is tenant-facing (Retail Tenant Hub), not shopper-facing — [App Store: Retail Tenant Hub – Brookfield](https://apps.apple.com/us/app/id1478140127)
- Simon claims more than 2 billion annual visits globally (company claim) — [Digiday (Sept 2026)](https://digiday.com/media/location-data-fuels-mall-giant-simons-new-pitch-to-advertisers/)

**Proximity-marketing history and case studies**
- Google ended Nearby Notifications (Dec 2018) over spam (see section 2) — [9to5Google](https://9to5google.com/2018/10/25/google-killing-location-notifications/)
- Annalect, "Beacons fail to light up retail marketing": some stores scaled back beacon deployments after pilots because of a lukewarm customer reception — [Annalect](https://annalect.com/beacons-fail-light-retail-marketing)
- CPGMatters retrospective: by the 2020s most major in-store beacon deployments had been quietly wound down or scaled back — [CPGMatters](https://cpgmatters.com/node/44)
- 9to5Mac (Oct 2018) and Cult of Mac reported beacon adoption slowing "to a trickle" — [9to5Mac](https://9to5mac.com/2018/10/29/beacon-adoption/); [Cult of Mac](https://www.cultofmac.com/586140/ibeacon-and-similar-beacon-use-slows-to-a-trickle/)
- Motley Fool (Dec 2016), "What ever happened to Apple iBeacons?" — [Motley Fool](https://www.fool.com/investing/2016/12/22/what-ever-happened-to-apple-ibeacons.aspx)
- Apple's own retail-store iBeacon rollout (2013) drew mixed early experiences — [MacRumors (Dec 2013)](https://www.macrumors.com/2013/12/06/early-experiences-with-apple-retail-store-ibeacon-technology-prove-mixed/)
- RetailCustomerExperience: a festival operator (AC Entertainment) cut its number of beacon messages because they detracted from the experience — [RetailCustomerExperience](https://www.retailcustomerexperience.com/articles/connect-the-issues-preventing-widespread-beacon-deployment/)
- Mall precedent (Nov 2011): US malls cancelled a holiday-season plan to track shoppers' movements via cellphone signals — [Consumerist (2011)](https://consumerist.com/2011/11/29/malls-cancel-plans-to-track-shoppers-movements-via-cellphone); [PhoneArena](https://www.phonearena.com/news/Malls-will-not-track-your-whereabouts-this-holiday-season-after-all_id24176)
- Retail Dive (c. 2014) on Westfield letting retailers interface with shoppers via mobile (early mall-app retailer messaging) — [Retail Dive / Mobile Commerce Daily](https://www.retaildive.com/ex/mobilecommercedaily/westfield-malls-let-retailers-interface-with-shoppers-via-mobile)

### Inferences
- Operators like Simon now monetize shopper location through Wi-Fi consent, loyalty and retail media (section 8), not through push-to-passersby. A startup offering "notify nearby shoppers" competes with the landlord's own media business unless it plugs into it.
- Parking utility (lot status, overflow, find-my-car) is a more defensible value proposition than "deals". Deal pushes are where historical fatigue and spam problems concentrated.

### Gaps
- I found no current (2024–2026) statistic on what share of US mall shoppers have a mall-operator app (Simon, Westfield/URW, Brookfield), and no published MAU or downloads from Simon.
- I found no named US mall beacon program with published before/after numbers. The case studies are retail stores and festivals, plus general retrospectives.
- I found no evidence that Simon or Westfield apps were retired; both are live.

## 7. Group location sharing in the mall (friends/family) — existing solutions and demand

### Takeaway
Free, ubiquitous solutions already exist and are heavily used. Apple Find My is preinstalled on iPhones, Google Maps has location sharing, and Life360 reached 107.7M global MAU (55.8M US) in Q3 2026 with 3.4M paying circles. 62% of Americans share location with someone (2025 survey). I found no evidence of demand for a mall-specific group-location feature. Any such feature would compete with incumbent defaults that families already use.

### Cited Findings
- Life360 Q3 2026 (quarter ended Sept 30, 2026; reported Nov 9, 2026): 107.7M global MAU, up 17% YoY (from 102.4M in Q2). US MAU 55.8M, international 51.9M (+21% YoY). Record net Paying Circle additions of 188K brought the total to 3.4M — [Life360 Q3 2026 results (investor site)](https://investors.life360.com/news-releases/news-release-details/life360-reports-q3-2026-results); [GlobeNewswire release](https://www.globenewswire.com/news-release/2026/11/09/3398950/0/en/life360-reports-q3-2026-results.html); [Kalkine summary](https://kalkine.com.au/news/technology/life360-asx360-q3-2026-subscriptions-advertising-and-guidance)
- Life360 monetizes through subscriptions plus a growing advertising line, per coverage of the Q3 2026 results. Detailed revenue figures were not retrieved (pages returned 403) — [Kalkine](https://kalkine.com.au/news/technology/life360-asx360-q3-2026-subscriptions-advertising-and-guidance); [Quartr Q3 2026 summary](https://quartr.com/events/life360-inc-360-q3-2026_3gjtYEnl)
- All About Cookies survey (Aug 2025; 1,000 US adults; published Sept 9, 2025):
  - 62% of Americans share their mobile location with a loved one or friend: Gen Z 75%, Millennials 70%, Gen X 49%, Boomers 49%.
  - 78% of sharers cite safety as the motive.
  - Spouse or partner is the most common recipient, then children and parents.
  - About 1 in 4 who share with close friends regret it.
  - The article names Find My (preinstalled on most smartphones) and Life360 as examples.
  — [All About Cookies location-sharing survey](https://allaboutcookies.org/location-sharing-survey)
- Older data: Panda Security (Feb 2020, 1,000 Americans) found 65% had never used their phone's location-sharing feature, showing rapid growth since — [Panda Security](https://www.pandasecurity.com/en/mediacenter/tips/americans-dont-trust-location-sharing/)
- Life360-commissioned survey (2013 fieldwork, published 2014, vendor): safety is the main reason to share, and sharing is tied more to family than to friends — [Life360 press](https://www.life360.com/press/survey-reveals-that-majority-of-smartphone-users-share-their-location-through-an-app)

### Inferences
- People who want to find each other in an outlet mall already can, at zero cost, with Find My, Google Maps sharing or Life360. A mall-specific version would need a unique hook, such as indoor or store-level precision from Simon/Mappedin maps or "meet at the car" tied to parking data, to overcome default-app inertia. No demand evidence for that was found.
- Group sharing adds privacy and safety liability (minors, stalking concerns) for a small startup with little upside. It is a weak candidate for an early feature.

### Gaps
- No current independent usage statistics specific to Apple Find My people-sharing or Google Maps location sharing.
- No survey or evidence on demand for venue- or mall-specific group location sharing.
- Life360 Q3 2026 revenue breakdown not retrieved (403 errors).

## 8. Showing deals and shop locations via store POS integration — existing products and realism for a startup

### Takeaway
Mall directories and deals already exist through the landlord's stack. Simon's maps and directories run on Mappedin (200+ centers since 2017, now a "Premium Directory" with product search and real-time updates). Simon+ connects 500+ retailers for loyalty. Simon Media Network (launched late Aug 2026; about 4,000 screens, 200+ centers) sells location-based audiences. I found no evidence that mall-level apps integrate directly with tenants' POS systems. Each retailer owns its POS, and Simon's own retailer-facing loyalty program is the natural integration point. Direct POS integration across dozens of national-chain tenants is unrealistic for an early-stage startup. Partnering with Simon's existing channels is the realistic path.

### Cited Findings
**Mall directories / indoor maps**
- Mappedin and Simon partnered in 2017 to deploy digital maps at more than 200 Simon centers. Simon used Mappedin's React Native SDK to put maps of its 200 centers into the Simon mobile app (vendor-published) — [Mappedin news: Simon](https://www.mappedin.com/resources/news/mappedin-delivers-a-unified-real-time-digital-customer-experience-for-simon-shopping-centers/); [Mappedin case study: Simon](https://www.mappedin.com/resources/case-study/simon-delivering-a-high-end-mobile-shopping-experience/); [Mappedin Simon case study PDF](https://mappedin.com/static/a781086922f37de88cecb5b6b6d45275/Simon_Property_Group_Case_Study_29cd2ca005.pdf)
- Mappedin says Simon and Mappedin launched a "Premium Directory", now live across hundreds of properties, with product search, custom branding and real-time updates. Kiosk maps can be handed off to phones via text message or QR code ("Mobile Pass") (vendor) — [Mappedin: malls](https://mappedin.com/industries/malls); [Mappedin Mall Solutions info pack](https://info.mappedin.com/hubfs/info-packs/Mappedin-Mall-Solutions-Info.pdf?hsLang=en)
- Macerich deployed Mappedin's Digital Directory in 19 US malls (vendor) — [Mappedin: Macerich case study](https://www.mappedin.com/resources/case-study/macerich-increases-digital-touchpoints/)

**Simon's retail media network and data**
- Simon Media Network launched in late August 2026 (Digiday, Sept 2, 2026, said "last week"):
  - It builds on almost 4,000 digital screens across more than 200 centers.
  - It is pitched as an "audience intelligence product" using Wi-Fi location data, Simon+ loyalty data, ShopSimon and third-party data.
  - Simon claims it measures incrementality against control groups, and offers managed and self-service options.
  — [Digiday (Sept 2026)](https://digiday.com/media/location-data-fuels-mall-giant-simons-new-pitch-to-advertisers/); [Modern Retail](https://modernretail.co/marketing/location-data-fuels-mall-giant-simons-new-pitch-to-advertisers); [Adweek](https://www.adweek.com/commerce/the-us-biggest-mall-operator-is-launching-an-ad-business/); [Finviz/press release](https://finviz.com/news/386340/simon-launches-simon-media-network-turning-real-world-consumer-behavior-into-measurable-business-impact); [invidis (Aug 2026)](https://invidis.com/news/2026/08/simon-mall-giant-launches-retail-media-network/)
- Earlier (April 2025), Simon Media & Experiences added first-party data capabilities, sold on a CPM basis to tenant and non-tenant brands — [Chain Store Age](https://chainstoreage.com/simon-launches-first-party-retail-data-capabilities-advertisers); [RetailWire press release](https://retailwire.com/press-releases/simon-launches-new-first-party-retail-data-capabilities/)
- Coverage also describes an IXD Network powered by Quividi audience measurement, placing brand campaigns on nearly 300 8-ft LED screens at Simon centers. The exact source and date were not pinned down — [AdExchanger](https://www.adexchanger.com/commerce/the-largest-shopping-mall-operator-has-its-own-retail-media-network/); [Chain Store Age](https://chainstoreage.com/simon-launches-retail-media-network)
- One analysis notes that uncertainty about the robustness of Simon Media Network's measurement could give brands pause — [eMarketer: Commerce media reaches the mall](https://www.emarketer.com/content/commerce-media-reaches-mall)
- Simon also runs tenant-facing apps (Simon Connect; Simon Sync for store employees), which give it an existing communication channel with tenants — [App Store: Simon Connect](https://apps.apple.com/us/app/simon-connect/id1633472430); [App Store: Simon Sync](https://apps.apple.com/us/app/-/id6747361474)
- Simon+ links 500+ retailers in a cross-retailer loyalty program (Nov 2025) — [Simon press release](https://investors.simon.com/news-releases/news-release-details/simonr-debuts-simontm-new-loyalty-program-connecting-retailers)

### Inferences
- Deals and store locations are already handled by the landlord's directory (Mappedin), app and loyalty program. Tenant marketing reaches shoppers through Simon's media network. The startup's differentiator is parking-availability AI. The pragmatic expansion is an API or data feed that Simon's app, Simon+, Mappedin directory screens or Simon Media Network can consume, such as "lot X full → promote nearby entrance or stores" or "parking-aware" ad triggers. Building a parallel consumer deals channel is the less promising path.
- Tenant POS integration is the wrong layer. Outlet tenants are mostly national chains (e.g., Nike, Coach) with corporate-controlled POS and promotions, so each would need its own integration and contract. Simon's loyalty program is the existing aggregation point. This is an inference; I found no source documenting how Simon+ connects to retailer transactions.
- The new Simon Media Network suggests Simon sees shopper-location monetization as its own business line. A startup pitching "notify nearby shoppers about deals" may be seen as competitive unless framed as feeding Simon's network.

### Gaps
- No source found on how Simon+ or any mall loyalty program technically ingests retailer transactions (POS integration, receipt scanning or card-linked offers).
- No examples found of a startup integrating with multiple mall tenants' POS systems. Feasibility rests on inference.
- Simon Media Network pricing, and whether third parties can supply data or triggers to it, were not found.
