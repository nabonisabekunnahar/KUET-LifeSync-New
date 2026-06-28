# Campus Connect 

Android campus-management application for both admins/CRs and normal students. The app is designed for academic notice management, gallery images, e-book/Drive resources, faculty information, CT tracking, student social posts, and campus bus tracking.

## Overview

Campus Connect is a Java-based Android project built with Gradle. It uses Firebase Authentication, Firestore, Realtime Database, Storage, Cloud Messaging, and Analytics to support university department/batch workflows.

The app has two main user roles:

- Admin/CR: manages academic information and uploads resources for students.
- Normal student: views academic information, creates social posts, interacts with posts, and tracks campus buses.

Main flow:

1. Open the splash screen.
2. Choose Admin/CR or Student.
3. Register or log in.
4. Use the role-specific dashboard and features.

## Features

### Admin/CR Section

- Admin/CR registration and login using Firebase Authentication.
- Admin profile storage in Firestore with name, email, roll, faculty, department, year, user ID, and FCM token.
- Dashboard for managing notices, gallery images, e-books, faculty information, and CT tracking.
- Notice upload with title, body, optional image, date/time, visibility option, and admin ownership.
- Gallery image upload support.
- E-book/resource management through saved Google Drive links.
- Faculty management with teacher name, email, phone, course, optional image, and course-wise grouping.
- CT tracking with CT number, date, course, teacher name, syllabus, status, and update flow.
- Firebase-backed filtering so admins see and manage their own batch/department data.

### Normal Student Section

- Student-side entry point from the splash screen.
- Student sign-up, login, and main screen structure under the `UserInterface` package.
- Student dashboard concept for academic and campus services.
- View notices based on batch, department, faculty, or wider visibility.
- View faculty/teacher information.
- View e-book and Drive resources uploaded by admins/CRs.
- View CT information and class-test status.

### Social Feed

- Student post creation module under `UserInterface/CreatePost`.
- Post-related classes are included for post data, post adapter, selected images, comments, and comment adapter.
- Intended social-media style flow:
  - create posts
  - attach selected images
  - view posts in a feed
  - like/dislike posts
  - comment on posts
  - manage post actions with menu icons
- UI resources are present for post items, comments, selected images, like/dislike, comment, delete, and more actions.
- Designed to store post content, images, comments, and reactions in Firebase.

### Bus Tracking

- Campus bus tracking is part of the normal student feature set.
- Intended student flow:
  - view campus bus information
  - check bus availability or current status
  - track bus movement/location from the student side
- Bus location can be shown on a map so students can see where the bus currently is.
- Location updates help students follow bus movement in real time or near real time.
- Students can receive notifications related to bus updates, such as location/status changes or important transport announcements.
- Map-based tracking makes it easier to identify route progress and estimate when a bus may arrive.
- Bus tracking belongs beside the student notice, social feed, CT, and resource features.

## Tech Stack

- Java
- Android SDK 34
- Minimum SDK 24
- Gradle / Android Gradle Plugin
- Firebase Authentication
- Firebase Firestore
- Firebase Realtime Database
- Firebase Storage
- Firebase Cloud Messaging
- Firebase Analytics
- Material Components
- Lottie
- Glide
- CircleImageView
- Jsoup

## Project Structure

```text
AdminApp/
+-- app/
|   +-- build.gradle
|   +-- google-services.json
|   +-- src/main/
|       +-- AndroidManifest.xml
|       +-- java/com/example/adminapp/
|       |   +-- AdminLogin.java
|       |   +-- AdminSignUp.java
|       |   +-- MainActivity.java
|       |   +-- SplashScreen.java
|       |   +-- UploadImage.java
|       |   +-- UploadNotice.java
|       |   +-- CtTracking/
|       |   +-- UserInterface/
|       |   |   +-- UserLogin.java
|       |   |   +-- UserSignUp.java
|       |   |   +-- UserMainActivity.java
|       |   |   +-- CreatePost/
|       |   +-- eBook/
|       |   +-- faculty/
|       +-- res/
|           +-- layout/
|           +-- drawable/
|           +-- menu/
|           +-- raw/
|           +-- values/
+-- build.gradle
+-- settings.gradle
+-- gradle/
```

## Firebase Data Model

Main Firebase areas used or planned by the app:

```text
Firestore
+-- Admin/{adminUid}
    +-- name
    +-- email
    +-- roll
    +-- faculty
    +-- department
    +-- year
    +-- userId
    +-- fcmToken

Realtime Database
+-- Notice/{faculty}/{department}/{year}/{noticeKey}
+-- teacher/{faculty}/{department}/{year}/{teacherKey}
+-- CT_Info/{faculty}/{department}/{year}/{ctKey}
+-- drive/{faculty}/{department}/{year}/{driveKey}
+-- posts/{postId}
+-- comments/{postId}/{commentId}
+-- reactions/{postId}/{userId}
+-- buses/{busId}

Storage
+-- Notice/
+-- TeacherImages/
+-- PostImages/
```

