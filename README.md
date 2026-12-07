# MoodVerse – Android Architecture Showcase

MoodVerse is an Android mood journal built with Kotlin and Jetpack Compose.
It analyzes journal entries **on the device** with TensorFlow Lite.

> **Note:** This repository is a portfolio showcase, not a runnable project.
> It contains selected source files to show the architecture. The full app is
> sold on [CodeCanyon](https://codecanyon.net/item/moodverse-ai-mood-journal-full-android-app-jetpack-compose/61348983).

<p align="center">
  <img src="preview_images/moodverse-high.png" width="700" alt="MoodVerse screens"/>
</p>

## Main features

- Daily journal entries
- On-device sentiment analysis (positive, negative, neutral)
- Mood history with weekly and monthly views
- Works fully offline; data is stored locally with Room

## Architecture

The app uses **MVVM** with one-way data flow:

```mermaid
flowchart LR
    UI[Compose screen] --> VM[ViewModel<br/>UI state]
    VM --> Repo[Repository]
    Repo --> DAO[Room DAO]
    DAO --> DB[(Room database)]
```

- **Screens** show a `UiState` from the ViewModel and send user actions back.
- **ViewModels** hold the screen logic and expose state with Kotlin Flow.
- **Repository** is the single place that reads and writes journal entries.
- **Hilt** provides the database, and the sentiment analyzer as a singleton,
  so the TensorFlow Lite model is loaded only once.
- **SentimentAnalyzer** labels an entry as Positive, Negative or Neutral on
  the device.

## Files in this repository

| Folder | What it shows |
|---|---|
| `data/database/` | Room entity, DAO and database |
| `data/repository/` | Repository between the database and the ViewModels |
| `ml/` | `SentimentAnalyzer`: runs the TensorFlow Lite model on the device |
| `ui/di/` | Hilt module for the database |
| `ui/screen/dashboard/` | Dashboard ViewModel, UI state and a chart helper |
| `ui/screen/editor/` | Entry editor UI state |

## Tech stack

Kotlin · Jetpack Compose · Material 3 · MVVM · Hilt · Room · Coroutines & Flow · TensorFlow Lite

## More screens

<p align="center">
  <img src="preview_images/1.png" width="250"/>
  <img src="preview_images/2.png" width="250"/>
  <img src="preview_images/3.png" width="250"/>
</p>

<p align="center">
  <img src="preview_images/4.png" width="250"/>
  <img src="preview_images/5.png" width="250"/>
  <img src="preview_images/6.png" width="250"/>
</p>
