# NYT Most Popular

An Android app (Java) that lists the New York Times **Most Popular** articles through the
[NYT Developer API](https://developer.nytimes.com/), with a details screen and an offline list of saved favourites.
Built in 2019 as a take-home Android assessment.

## Features

- Home screen to pick a list: **Most viewed**, **Most shared** or **Most emailed**
- Tabbed listing: **All articles** and **Favourites**
- Article list with thumbnails (Glide) and a details screen with the abstract and a link to the story
- Save or remove favourites; they are kept locally with `SharedPreferences`
- Retrofit + Gson networking with typed response models

## Tech stack

Java · Android SDK (Support Library, RecyclerView, ViewPager, Fragments) · Retrofit 2 · OkHttp 3 · Gson · Glide

## Project structure

```
NYT/app/src/main/java/com/example/nyt/
├── network/      # ApiClient (Retrofit setup) and ApiServices
├── models/       # API response models
├── adapters/     # RecyclerView and ViewPager adapters
├── listeners/    # adapter and data callbacks
├── ui/           # activities and the All / Favourites fragments
└── utils/
```

## API key

The NYT API key is **not** stored in the repository. Create a free key at <https://developer.nytimes.com/get-started>
and add it to `NYT/local.properties` (git-ignored):

```properties
NYT_API_KEY=your_key_here
```

It is exposed to the app as `BuildConfig.NYT_API_KEY`.

## Getting started

1. Clone the repository and open the `NYT` folder in Android Studio.
2. Let Android Studio sync Gradle. The project was written in 2019 against Android Gradle Plugin 3.x and the
   Support Library, so Android Studio may offer to upgrade the Gradle wrapper and plugin; accept the
   suggested upgrades if the sync fails on a recent IDE.
3. Run the `app` configuration on an emulator or device.

## License

[MIT](LICENSE)
