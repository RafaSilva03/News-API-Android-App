# 📰 News API Android App

An Android application developed in Kotlin and Jetpack Compose for browsing and viewing news using the **New York Times API**.

The project was developed individually as part of my Computer Science degree, with a focus on Android development, REST API integration and application architecture.

## 📌 Overview

The application retrieves news from the New York Times API and presents them through a simple Android interface.

Users can browse a list of news articles, open an article to view its details, and access the complete article through the original New York Times website.

## ✨ Features

- Browse Top Stories
- View a list of news articles
- Open an article to view its details
- Display article title and content summary
- Open the full article in the browser
- Retrieve article details through the New York Times Article Search API
- API key configuration through `local.properties`

## 🏗️ Architecture

The application follows a layered structure separating the main responsibilities:

```text
NewsApi
│
├── data
│   ├── remote
│   │   ├── api
│   │   └── model
│   │
│   └── repository
│
├── domain
│   ├── model
│   ├── repository
│   └── use_case
│
├── presentation
│   ├── news_list
│   └── news_detail
│
└── MainActivity.kt
```

### Data Layer

Responsible for communication with the New York Times API and repository implementation.

The application uses Retrofit to define and perform API requests and Gson for JSON conversion.

### Domain Layer

Contains the application's domain models, repository interfaces and use cases.

The *GetNewsUseCase* acts as an abstraction between the presentation layer and the repository.

### Presentation Layer

The presentation layer is divided into:

- News list screen
- News detail screen
- ViewModel responsible for managing news data and application state

## 🛠️ Technologies

- Kotlin
- Android
- Jetpack Compose
- Material 3
- Retrofit
- OkHttp
- Gson
- Coil
- Android Navigation
- ViewModel
- LiveData
- REST API
- New York Times API

## API Integration

Two API operations are implemented:

- **Top Stories API** — retrieves news for a selected section.
- **Article Search API** — retrieves detailed information about an article.

The application uses an API key stored locally and injected into the Android BuildConfig during the build process.

## 🔐 API Key Configuration

The API key is intentionally not included in the repository.

Create a *local.properties* file in the project root and add:
```text
NYT_API_KEY=your_api_key_here
```
The application reads this value during the Gradle build process.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Android application development with Kotlin
- Building user interfaces with Jetpack Compose
- Consuming REST APIs
- Working with Retrofit and Gson
- Managing asynchronous API requests
- Using ViewModel to manage application state
- Applying Repository and Use Case patterns
- Separating data, domain and presentation responsibilities
- Implementing navigation between screens
- Handling API configuration and environment-specific values

## 🎓 Academic Context

This project was developed individually as part of my Computer Science degree within the Mobile Development course.

The main goal was to gain practical experience in Android development and external API integration while applying a structured application architecture.

## 🚀 Getting Started

### Requirements

- Android Studio
- Android SDK
- Kotlin
- A New York Times API key
  
### Running the Application

1. Clone the repository.
2. Open the *NewsApi* project in Android Studio.
3. Create a *local.properties* file in the project root.
4. Add your New York Times API key.
5. Sync the Gradle project.
6. Build and run the application on an Android device or emulator.
