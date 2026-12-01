# App Store listing copy

Text for App Store Connect, with the field limits that apply. The wording describes Tapped as a summary of public EPA compliance records. It never calls water "safe" or implies a recent test (see App Review guideline 1.4 and [METHODOLOGY.md](METHODOLOGY.md)).

## Name (30 characters)

```
Tapped
```

If the name is unavailable, use `Tapped: Water Records` (21 characters).

## Subtitle (30 characters)

```
Tap water records near you
```

## Promotional text (170 characters; can be changed without a new release)

```
See at a glance whether EPA records show recent or open health-based violations for the water system serving your location.
```

## Description (4,000 characters)

```
Tapped tells you, at a glance, what public EPA records say about the tap water where you are.

Tap Locate, or type a ZIP code. Tapped finds the water system for the area and shows a clear result:

• Green: no health-based violations began in the last 12 months of EPA data, and none are open.
• Yellow: a recent health-based violation, an older one still on record as open, or open or repeated paperwork violations.
• Red: an urgent health-based violation, such as bacteria, nitrate, or a treatment failure, began in the last 12 months of EPA data and is still open.

Every result includes a short plain-language summary, the name of the water system, how many people it serves, and a link to its public record so you can read the source yourself.

Built for travelers and the curious:
• One tap. No account, no sign-up.
• Works with your approximate location, or a ZIP code you type.
• If no system is registered to a ZIP code, Tapped shows the main system for the city or the nearest ZIP code, and tells you so.
• Clear statement of how current the data is.

Private by design:
• Your location is converted to a ZIP code on your device. Only the five-digit ZIP code is sent to look up records.
• No ads, no analytics, no tracking.

Important: Tapped summarizes public regulatory records. It is not a water test, does not guarantee that water is safe to drink, and is not a substitute for advice from your local water utility or a medical professional. Records can lag behind current conditions, and a water system's registered address is not always the area it serves.

Data: US EPA drinking-water compliance records, via WaterViolations.org. Place data: GeoNames.
```

## Keywords (100 characters, comma-separated, no spaces)

```
tap water,drinking water,water quality,EPA,violations,contaminants,utility,travel,lead,records
```

## Category

- Primary: **Utilities**
- Secondary: **Travel**

Health & Fitness is deliberately avoided: it invites closer health-claim review, and Tapped reports regulatory records, not health advice.

## URLs

- Support URL: `https://easternlabs.app/tapped`
- Privacy policy URL: `https://easternlabs.app/tapped/privacy`
- Marketing URL: leave blank (or `https://easternlabs.app/tapped`)

## Copyright

```
2026 EasternLabs
```

## Age rating questionnaire

Answer "None" or "No" to every content question (no violence, no mature themes, no gambling, no user-generated content, no web browsing, no unrestricted web access). Expected rating: **4+**. For "Medical or health information", answer that the app does not provide medical or treatment advice: it summarizes public regulatory records.

## Content rights

Answer **Yes**, the app shows third-party content, and confirm that the necessary rights are held: EPA records are US government works in the public domain (retrieved through WaterViolations.org, which asks for a link back), and GeoNames postal data is licensed CC BY 4.0. Both are credited in the About screen (see [NOTICE.md](../NOTICE.md)).

## Pricing

Free, all countries and regions.

## App Privacy ("nutrition label")

- Data collected: **Coarse Location** (the ZIP code).
- Purpose: **App Functionality**.
- Linked to the user's identity: **No**.
- Used for tracking: **No**.
- No other data types.

## App Review notes

```
A screen recording from a physical iPhone, starting at app launch, is attached.

PURPOSE AND AUDIENCE
Public drinking-water compliance records are hard to find and read. Tapped shows, for a US ZIP code, what EPA records say about the local water system: a green, yellow, or red status, a plain-language summary, and a link to the public record. It is for travelers, people who have recently moved, and residents curious about their tap water. It does not test water and does not claim water is safe; results carry a not-a-guarantee disclaimer.

HOW TO USE (no account, login, or sample files needed)
1. Tap "Locate" and allow location access, or type a ZIP code and tap the arrow. Samples: 21231 (Baltimore, MD), 60601 (Chicago, IL).
2. Read the status, summary, and water system. "View EPA record" opens the source.
3. Tap the star beside a place name to save it. The star at top left lists saved places.
4. The info button at top right shows data sources and privacy details.
The app has no accounts, user-generated content, purchases, subscriptions, or ads.

EXTERNAL SERVICES
- Our own API on Cloudflare Workers with Workers KV for caching.
- US EPA Safe Drinking Water Information System records, retrieved through WaterViolations.org.
- GeoNames postal code data.
- Apple Core Location and CLGeocoder, to convert between location and ZIP code.
No authentication, payment, analytics, advertising, or AI services are used.

PRIVACY
Location is converted to a ZIP code with Apple's geocoder. Only the 5-digit ZIP code is sent to our API. Saved places stay on the device.

REGIONAL DIFFERENCES
The app behaves the same in every region. Its records cover US locations only; a location outside the US shows a "Not covered yet" message.

REGULATED INDUSTRY AND THIRD-PARTY MATERIAL
Tapped is not in a highly regulated industry and gives no medical advice. EPA records are US government works in the public domain; WaterViolations.org asks for a link back, which the app provides. GeoNames data is licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) and credited in the app. Tapped is not affiliated with or endorsed by the EPA.

Privacy policy: https://easternlabs.app/tapped/privacy
Contact: support@easternlabs.app
```

## What's New (first release)

```
First release.
```

## Screenshots

Captured from an iPhone 17 Pro Max simulator (1320 x 2868 px, the 6.9-inch size) running a Release build against the live API, with a clean 9:41 status bar. Files are in [design/screenshots](../design/screenshots):

1. `01-idle.png`: the Locate orb.
2. `02-green.png`: a green result (Philadelphia, 19103).
3. `03-yellow.png`: a yellow result with its explanation (Chicago, 60614).
4. `04-saved.png`: the saved-locations list.
5. `05-about.png`: data sources and privacy.

Results reflect the live data at the time of capture. Re-capture before submission if the data refresh, scoring, or layout changes.
