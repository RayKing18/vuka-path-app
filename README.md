# vuka-path-app
Vuka Path Flutter App - Android IOS Windows

## Overview

**Vuka Path App** is a cross-platform mobile application built using Flutter for Android, iOS, and Windows.

It is the front-end companion to the Vuka Path ecosystem, designed to help students explore careers, take assessments, and receive personalized career guidance powered by the Vuka Path API.


##Purpose

Many students struggle with deciding what career to pursue due to lack of guidance and structured information.

Vuka Path App solves this by providing:

* Career discovery tools
* Interactive assessments
* Personalized career recommendations
* Career roadmaps
* Progress tracking


##Key Features

###User Onboarding

* Create user profile (age, education level, interests)
* Simple and guided onboarding flow

###Career Assessment

* Interactive quiz system
* Personality + skill-based evaluation
* Real-time scoring

###Career Recommendations

* AI/logic-based career matching
* Ranked career suggestions
* Detailed career insights

###Career Roadmaps

* Step-by-step learning paths
* Required skills and certifications
* Study recommendations

###Progress Tracking

* Save career goals
* Track completed milestones
* Visual progress dashboard

---

##Tech Stack

* Flutter (Dart)
* Flutter Material UI
* REST API integration (Vuka Path API)
* State Management (Provider / Riverpod / Bloc - optional)
* HTTP package for API calls

---

##Project Structure

```
vuka-path-app/
 ├── lib/
 │   ├── main.dart
 │   ├── screens/
 │   ├── widgets/
 │   ├── models/
 │   ├── services/
 │   ├── providers/
 │   └── utils/
 ├── assets/
 ├── pubspec.yaml
 ├── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/vuka-path-app.git
```

### 2. Navigate into the project

```bash
cd vuka-path-app
```

### 3. Install dependencies

```bash
flutter pub get
```

### 4. Run the app

```bash
flutter run
```


## Backend Integration

This app connects to the **Vuka Path API (Spring Boot backend)**:

Example API endpoints:

* `/api/users`
* `/api/careers`
* `/api/assessments`
* `/api/recommendations`

Make sure the backend is running before launching the app.

---

## Cloud & Deployment (Future Enhancements)

* Firebase Authentication integration
* Push notifications
* CI/CD with GitHub Actions
* Play Store & App Store deployment
* Cloud backend hosting (AWS / Azure)

---

## 📈 Future Improvements

* AI career chatbot
* Offline mode
* Gamified learning system
* Real-time internship updates
* Social/community features

---

## Author

**Ray**
South Africa 🇿🇦
Building a cloud-powered career guidance ecosystem for students.

---

## Goal

To help students confidently choose careers using structured guidance, assessments, and real-world opportunities.
