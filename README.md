# Landmarked

[App Store](https://apps.apple.com/app/id6849889796) · [Google Play](https://play.google.com/store/apps/details?id=site.landmarked.app)

A travel map that fills in as you go, for iPhone, Android and the web.

<p>
  <img src="map.jpg" width="24%" alt="Map with the visited regions coloured in">
  <img src="place.jpg" width="24%" alt="A place with its stamp, visit date and photos">
  <img src="passport.jpg" width="24%" alt="Passport with countries, regions and area covered">
  <img src="countries.jpg" width="24%" alt="Countries view">
</p>

## What it does

- Mark the regions you have visited, with the date of each visit
- Collect a postage stamp for every region
- See your countries, regions and square kilometres in a passport
- Keep photos and private notes with each place
- Fill in a shared map with a partner, friends or family

## How it is built

One backend serving three clients, with the shared rules written once.

| Part | Technology |
|---|---|
| Mobile | Expo and React Native |
| Web | React and Vite |
| Shared logic | TypeScript package: plan limits, achievements, API client |
| API | Python, FastAPI, AWS Lambda |
| Data and files | MongoDB, Cloudflare R2 |
| Sign-in | Firebase Authentication |

Two decisions I like:

- **Limits are defined in one file** that both the apps and the API read, and the API enforces them again. The client is never trusted.
- **Nothing is deleted when a plan ends.** Photos over the limit are locked, not removed.

The source code is private. This repository only describes the project.
