# MELO Music

An Android app for streaming music and podcasts, built with Kotlin, Jetpack Compose and Firebase. It includes an admin area for managing the catalogue.

<p align="center">
  <img src="docs/home.jpg" width="240" alt="Home screen" />
  <img src="docs/play.jpg" width="240" alt="Player screen" />
  <img src="docs/chart.jpg" width="240" alt="Chart screen" />
</p>

## Features

**Listeners**

- Register and log in with email and password
- Browse categories, new releases and a play-count chart
- Search for music and play random tracks
- Play music and podcasts
- Save favourites and build playlists
- Share songs inside the app and comment on podcasts

**Admins**

- Add, edit and delete categories, songs and podcasts
- Upload cover images and audio files
- View users

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Kotlin 1.9 |
| UI | Jetpack Compose, Material 3, Navigation Compose, Coil |
| Architecture | ViewModels with Compose screens |
| Playback | Android `MediaPlayer` in services |
| Backend | Firebase Authentication, Realtime Database and Cloud Storage |
| Android | minSdk 24, targetSdk 34 |

## Getting started

You need Android Studio and a Firebase project.

1. Clone the repository and open it in Android Studio:

   ```bash
   git clone https://github.com/ancoldly/melomusic.git
   ```

2. In the Firebase console, add an Android app with the package name `com.example.myapplication`. Enable **Email/Password** authentication, **Realtime Database** and **Storage**.

3. Download `google-services.json` and replace the file in `app/`.

4. Choose the admin account. The app recognises the admin by an email address written in `Login.kt`, `LoginViewModel.kt` and `HomeScreen.kt`. Replace it with your own.

5. Sync Gradle and run the `app` configuration. Android Studio sets the SDK path in `local.properties` for your machine.

The admin check runs only in the app. Restrict writes in your Firebase security rules as well.

## Project structure

```text
app/src/main/java/com/example/myapplication/
├── admin/          # Admin screens
├── app/            # Route definitions
├── components/     # Shared UI, including bottom navigation
├── data/           # Data models
├── login/          # Login state and logic
├── repository/     # Firebase authentication
├── screens/        # Listener screens
├── viewmodel/      # State and Realtime Database access
├── MusicService.kt
├── PodcastService.kt
└── Navigation.kt
```

## Data model

Realtime Database uses these top-level nodes: `users`, `categories`, `songs`, `podcasts`, `playlists`, `favorites`, `listPodcasts`, `commentPodcast` and `sharedMusics`.

## More screenshots

<details>
<summary>Show all screens</summary>

<p align="center">
  <img src="docs/home.jpg" alt="home screen" width="240" />
  <img src="docs/category.jpg" alt="category screen" width="240" />
  <img src="docs/chart.jpg" alt="chart screen" width="240" />
</p>

<p align="center">
  <img src="docs/search.jpg" alt="search screen" width="240" />
  <img src="docs/play.jpg" alt="play screen" width="240" />
  <img src="docs/like.jpg" alt="like screen" width="240" />
</p>

<p align="center">
  <img src="docs/share.jpg" alt="share screen" width="240" />
  <img src="docs/profile.jpg" alt="profile screen" width="240" />
  <img src="docs/login.jpg" alt="login screen" width="240" />
</p>

<p align="center">
  <img src="docs/create_playlist.jpg" alt="create_playlist screen" width="240" />
  <img src="docs/detail_playlist.jpg" alt="detail_playlist screen" width="240" />
  <img src="docs/save_playlist.jpg" alt="save_playlist screen" width="240" />
</p>

<p align="center">
  <img src="docs/podcast.jpg" alt="podcast screen" width="240" />
  <img src="docs/admin_category.jpg" alt="admin_category screen" width="240" />
  <img src="docs/admin_music.jpg" alt="admin_music screen" width="240" />
</p>

<p align="center">
  <img src="docs/admin_podcast.jpg" alt="admin_podcast screen" width="240" />
</p>

</details>
