# Crypto Tracker

Crypto Tracker is an Android app for browsing cryptocurrency prices and market data. Select a coin to see its price history. On wider screens, the list and selected coin appear side by side.

[Portfolio case study](https://ahmedraba.github.io/#crypto-tracker)

## Features

- Browse coins with their price, market cap, and 24-hour price change.
- Open a coin to see its market data and a price history chart.
- Use a single pane on compact screens and a list-detail layout where space allows.

The app uses Kotlin, Jetpack Compose, Material 3 Adaptive navigation, Ktor, and Koin. Its presentation layer uses MVI and unidirectional state flow.

## Screenshots

| Coin list | Coin details |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/f5320169-5651-4ab1-bcda-9e60e8ff585f" alt="Coin list with prices and 24-hour changes" width="280"> | <img src="https://github.com/user-attachments/assets/a9c56f7d-64d6-4d6a-8eb7-ce701882b1fc" alt="Coin details and price history chart" width="280"> |

<img src="https://github.com/user-attachments/assets/4b55dcfe-929f-4b63-915a-ebc14561c108" alt="Coin list beside the selected coin's price chart" width="700">

## Demo

https://github.com/user-attachments/assets/199f1549-8ae8-40d6-acb5-b04fd3d5d99d

## Build

Use JDK 17 and Android SDK Platform 35. The app supports Android 7.0 (API 24) and later.

```sh
./gradlew :app:assembleDebug
```

On Windows, use `.\gradlew.bat :app:assembleDebug`.

Market data depends on the legacy CoinCap v2 endpoint configured in `app/build.gradle.kts`. If that endpoint is unavailable, the coin list and charts cannot load.

## Credit

Built as part of Philipp Lackner’s course *The Best Practice Guide to Android Architecture*.
