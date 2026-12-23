# SewaGo: Car Rental Booking App

> INFO 4335 Mobile Application Development | Final Group Project | Semester 1, 2026/2027
> Kulliyyah of Information and Communication Technology, IIUM

## 1. Group Members

| No | Full Name | Matric No. | Role | Modules Owned |
|----|-----------|------------|------|---------------|
| 1 | Farhan Affan bin S Salahudin | 2310215 | A: Authentication & Profile Lead | Login/Register, Profile, Licence Upload, Firebase setup, Navigation & Theme |
| 2 | Mohamad Fazwan bin Fadzli | 2317181 | B: Car Catalogue Lead | Car Listing, Search & Filter, Car Details, Admin Car Management |
| 3 | Idham Zakwan bin Mat Yazi | 2318121 | C: Booking & Reservation Lead | Date Selection, Price Calculation, Double-booking Prevention, My Bookings, QR Receipt |

### Task Division

| Task | Farhan (A) | Fazwan (B) | Idham (C) |
|------|:---:|:---:|:---:|
| Firebase project & app setup | ✅ | | |
| go_router navigation & app theme | ✅ | | |
| Firebase Authentication (email/password) | ✅ | | |
| Register / Login / Forgot Password screens | ✅ | | |
| Profile screen, profile photo & licence upload | ✅ | | |
| `AuthProvider` + `users` collection | ✅ | | |
| Car listing screen (GridView) | | ✅ | |
| Search & filter | | ✅ | |
| Car detail screen with image gallery | | ✅ | |
| Admin: add / edit / delete car + image upload | | ✅ | |
| `CarProvider` + `cars` collection | | ✅ | |
| Booking form | | | ✅ |
| Total price calculation | | | ✅ |
| Double-booking prevention | | | ✅ |
| My Bookings screen (view, cancel) | | | ✅ |
| QR booking receipt | | | ✅ |
| `BookingProvider` + `bookings` collection | | | ✅ |
| README, testing & integration | ✅ | ✅ | ✅ |

## 2. Project Title

**SewaGo: A Mobile Car Rental Booking Application for Students and Local Travellers**

## 3. Introduction

### Problem Statement

Many small car rentals in Malaysia, including those used by university students, take bookings through WhatsApp, phone calls and social media. This causes:

- **No real-time availability.** Customers must ask the owner if a car is free and wait for a reply.
- **Double bookings.** Manual records can lead to one car being promised to two customers.
- **Unclear pricing.** Customers have to work out the total cost themselves.
- **Scattered records.** There is no clear history of past and upcoming bookings.

### Motivation

Many IIUM students rent cars to return to their hometowns, attend events or travel during semester breaks. A dedicated app removes the back-and-forth messaging and keeps a reliable record of every booking.

### Relevance

SewaGo falls under the Business and Tourism domains. It digitises a common small-business process using Flutter and Firebase. It is Shariah-compliant: pricing is transparent with no hidden fees, there are no interest-based charges, and all content and imagery are appropriate.

## 4. Objectives

1. Allow users to register, log in and reset their password using Firebase Authentication.
2. Display all available cars with images, specifications and daily price, with filtering by four criteria (type, price, seats, transmission) and search by name or brand.
3. Calculate and show the total price for a chosen date range before the user confirms.
4. Reject 100% of bookings whose dates overlap an existing confirmed booking for the same car.
5. Allow users to view and cancel their bookings, and show a QR receipt for each confirmed booking.
6. Allow an admin to add, edit and delete cars, including uploading car images.

## 5. Target Users

**Primary users (customers)**
- IIUM and other university students in the Klang Valley who need a car for short trips, balik kampung or events.
- Local travellers and families looking for an affordable daily rental.

**Secondary users (admin / rental owner)**
- Small car rental owners who want to manage their car list in one place.

## 6. Features & Functionalities

### Module A: Authentication & Profile (Farhan)

| Feature | Description | Key Widgets / Components |
|---------|-------------|--------------------------|
| Register | Name, email, phone, password with validation | `Form`, `TextFormField` |
| Login | Email/password with error messages | `Form`, `ElevatedButton`, `SnackBar` |
| Forgot Password | Sends a reset email | `TextFormField`, `AlertDialog` |
| Profile | View/edit name and phone, upload photo | `CircleAvatar`, `image_picker` |
| Licence Upload | Licence photo required before first booking | `image_picker`, Firebase Storage |
| Navigation & Theme | Bottom navigation bar and consistent colours | `go_router`, `ThemeData`, `NavigationBar` |

### Module B: Car Catalogue (Fazwan)

| Feature | Description | Key Widgets / Components |
|---------|-------------|--------------------------|
| Car Listing | Grid of cars with image, name and daily price | `GridView.builder`, `Card`, `cached_network_image` |
| Search | By name or brand | `SearchBar` |
| Filter | Type, price range, seats, transmission | `ChoiceChip`, `RangeSlider`, bottom sheet |
| Car Details | Image gallery, specs, price, Book Now | `PageView`, `Row`, `Column` |
| Manage Cars (admin) | Add, edit, delete, upload multiple images | `Form`, `image_picker`, Firebase Storage |

### Module C: Booking & Reservation (Idham)

| Feature | Description | Key Widgets / Components |
|---------|-------------|--------------------------|
| Select Dates | Booked dates are greyed out | `table_calendar` |
| Booking Form | Pickup location and time, notes | `Form`, `DropdownButtonFormField`, `showTimePicker` |
| Price Summary | Days × daily price, counting both pickup and return dates | `ListTile`, `intl` |
| Double-booking Check | Each car date can be reserved only once | Firestore transaction |
| My Bookings | Upcoming / Completed / Cancelled tabs | `TabBar`, `ListView.builder` |
| QR Receipt | QR code of the booking ID for pickup verification | `qr_flutter` |

**Payment:** simulated only ("Pay at counter"). No payment gateway and no interest-based late charges.

## 7. UI Mock-up

Low-fidelity wireframes of the key screens.

### 7.1 Login
```
+-------------------------+
|         SewaGo          |
|   Sewa kereta, mudah    |
|                         |
|  [ Email              ] |
|  [ Password      (eye)] |
|         Forgot password?|
|  [        LOGIN       ] |
|                         |
|  No account? Register   |
+-------------------------+
```

### 7.2 Home / Car Listing
```
+-------------------------+
| Hi, Farhan              |
| [ Search car     ] [=]  |
| [All] [Sedan] [MPV] ... |
| +---------+ +---------+ |
| |  [img]  | |  [img]  | |
| | Myvi    | | Bezza   | |
| | RM90/day| | RM80/day| |
| +---------+ +---------+ |
|-------------------------|
| Home  Bookings  Profile |
+-------------------------+
```

### 7.3 Car Details
```
+-------------------------+
| <                       |
|  [      car image     ] |
|         * o o           |
| Perodua Myvi 1.5 AV     |
| RM90 / day              |
| 5 seats | Auto | RON95  |
| Description ........... |
|  [      BOOK NOW      ] |
+-------------------------+
```

### 7.4 Booking
```
+-------------------------+
| < Book Perodua Myvi     |
|      January 2027       |
|  S  M  T  W  T  F  S    |
|                 1  2    |
|  3  4  5  6 [7][8][9]   |
| 10 11 12 XX XX 15 16    |
| XX = already booked     |
| Pickup: [KL Sentral  v] |
| Time:   [10:00 AM    v] |
| 3 days x RM90           |
| Total:           RM270  |
|  [  CONFIRM BOOKING   ] |
+-------------------------+
```

### 7.5 My Bookings
```
+-------------------------+
| My Bookings             |
| [Upcoming][Done][Cancel]|
| +---------------------+ |
| | [img] Myvi          | |
| | 7-9 Jan 2027        | |
| | RM270 - Confirmed   | |
| | [View QR] [Cancel]  | |
| +---------------------+ |
|-------------------------|
| Home  Bookings  Profile |
+-------------------------+
```

### 7.6 QR Receipt
```
+-------------------------+
| < Booking Receipt       |
|       [ QR CODE ]       |
|    Booking #SG2X91K     |
| Car:    Perodua Myvi    |
| Dates:  7-9 Jan 2027    |
| Pickup: KL Sentral      |
| Total:  RM270           |
| Show this at pickup.    |
+-------------------------+
```

### 7.7 Profile
```
+-------------------------+
| Profile                 |
|        ( photo )        |
|      Farhan Affan       |
|    farhan@email.com     |
| Phone:   01x-xxxxxxx    |
| Licence: Uploaded       |
| [ Re-upload licence   ] |
| [ Edit Profile        ] |
| [ Manage Cars (admin) ] |
| [ Logout              ] |
|-------------------------|
| Home  Bookings  Profile |
+-------------------------+
```

### 7.8 Admin: Add Car
```
+-------------------------+
| < Add New Car           |
| [img] [img] [ + ]       |
| Name:      [__________] |
| Brand:     [__________] |
| Type:      [Sedan    v] |
| Seats:     [5        v] |
| Fuel:      [RON95    v] |
| Trans:     (o)Auto ( )Man|
| Price/day: [RM _______] |
| Description: [________] |
|  [      SAVE CAR      ] |
+-------------------------+
```

## 8. Architecture / Technical Design

### Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Flutter (Dart), Material Design 3 |
| State Management | Provider (`ChangeNotifier`) |
| Navigation | go_router (named routes + auth redirect) |
| Backend | Firebase Authentication, Cloud Firestore, Firebase Storage |

### Why Provider?

Provider is listed in the Flutter state management docs, is simple enough for all members to learn quickly, and lets each module own its own `ChangeNotifier` (`AuthProvider`, `CarProvider`, `BookingProvider`), so members can work in parallel.

### External Packages

| Package | Purpose | Module |
|---------|---------|--------|
| `provider` | State management | All |
| `go_router` | Navigation | A |
| `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage` | Firebase services | All |
| `image_picker` | Pick images | A, B |
| `cached_network_image` | Load and cache car images | B |
| `table_calendar` | Calendar with blocked dates | C |
| `qr_flutter` | QR receipt | C |
| `intl` | Date and currency formatting | C |

### Folder Structure

```
lib/
├── main.dart
├── app.dart                    # MaterialApp.router + theme
├── core/
│   ├── router/app_router.dart  # (A)
│   ├── theme/app_theme.dart    # (A)
│   └── utils/validators.dart
├── models/                     # user, car, booking
├── services/
│   ├── auth_service.dart       # (A)
│   ├── storage_service.dart    # shared image upload
│   ├── car_service.dart        # (B)
│   └── booking_service.dart    # (C)
├── providers/
│   ├── auth_provider.dart      # (A)
│   ├── car_provider.dart       # (B)
│   └── booking_provider.dart   # (C)
├── screens/
│   ├── auth/                   # (A)
│   ├── profile/                # (A)
│   ├── cars/                   # (B)
│   ├── admin/                  # (B)
│   └── booking/                # (C)
└── widgets/                    # car_card, booking_card, buttons, fields
```

### Widget Tree (simplified)

```
SewaGoApp (MultiProvider)
└── MaterialApp.router
    ├── /login          → LoginScreen
    ├── /register       → RegisterScreen
    ├── /forgot         → ForgotPasswordScreen
    └── ShellRoute      → MainShell (NavigationBar)
        ├── /home       → CarListScreen
        │   ├── /car/:id     → CarDetailScreen
        │   └── /book/:id    → BookingFormScreen
        ├── /bookings   → MyBookingsScreen
        │   └── /receipt/:id → ReceiptScreen
        └── /profile    → ProfileScreen
            └── /admin/cars  → ManageCarsScreen (admin only)
```

## 9. Data Model

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : makes
    CARS ||--o{ BOOKINGS : "is booked in"
    CARS ||--o{ BOOKED_DATES : reserves
    BOOKINGS ||--|{ BOOKED_DATES : holds

    USERS {
        string uid PK
        string name
        string email
        string phone
        string photoUrl
        string licenceUrl
        string role "customer or admin"
        timestamp createdAt
    }
    CARS {
        string carId PK
        string name
        string brand
        string type "Sedan, Hatchback, MPV, SUV"
        int seats
        string transmission "Auto or Manual"
        string fuel
        double pricePerDay
        string description
        array imageUrls
        bool isAvailable
        timestamp createdAt
    }
    BOOKINGS {
        string bookingId PK
        string userId FK
        string carId FK
        string carName
        timestamp pickupDate
        timestamp returnDate
        string pickupLocation
        string pickupTime
        string notes
        int totalDays
        double totalPrice
        string status "confirmed or cancelled"
        timestamp createdAt
    }
    BOOKED_DATES {
        string date PK "yyyy-MM-dd"
        string bookingId FK
    }
```

### Firestore Structure
```
users/{uid}
cars/{carId}
cars/{carId}/bookedDates/{yyyy-MM-dd}
bookings/{bookingId}
```

### Firebase Storage Structure
```
users/{uid}/profile.jpg
users/{uid}/licence.jpg
cars/{carId}/{imageIndex}.jpg
```

### Double-booking Rule

Each booked day of a car is stored as one document in `bookedDates`. A booking runs in a single Firestore transaction:

1. Read the `bookedDates` document for every selected day.
2. If any of them exists, reject the booking.
3. Otherwise, create the booking and all the date documents together.

This stops two users who book at the same moment from both succeeding. Cancelling a booking deletes its date documents. The calendar reads only `bookedDates`, so customers do not see other customers' booking details.

A confirmed booking is shown as **Completed** once its return date has passed.

## 10. Flowchart / Sequence Diagram

### User Navigation Flow

```mermaid
flowchart TD
    A([App Launch]) --> B{Logged in?}
    B -- No --> C[Login]
    C --> C1[Register]
    C --> C2[Forgot Password]
    C1 --> C
    C2 --> C
    C -- Success --> D[Home: Car Listing]
    B -- Yes --> D
    D --> E[Search / Filter]
    E --> D
    D --> F[Car Details]
    F --> G{Licence uploaded?}
    G -- No --> H[Profile: Upload Licence]
    H --> F
    G -- Yes --> I[Select Dates and Location]
    I --> K[Price Summary]
    K --> L[Confirm Booking]
    L --> J{Dates still free?}
    J -- No --> I
    J -- Yes --> M[QR Receipt]
    M --> N[My Bookings]
    N --> O{Cancel?}
    O -- Yes --> P[Status = cancelled, dates released]
    D --> Q[Profile]
    Q -- Admin only --> S[Manage Cars]
```

### Booking Sequence Diagram

```mermaid
sequenceDiagram
    actor U as User
    participant App as SewaGo App
    participant BP as BookingProvider
    participant FS as Cloud Firestore
    U->>App: Select car, dates and pickup location
    App->>BP: createBooking()
    BP->>FS: Start transaction, read selected dates
    FS-->>BP: Date documents
    alt Any date already booked
        BP-->>App: Car not available
        App-->>U: SnackBar "Dates already booked"
    else All dates free
        BP->>FS: Write booking and date documents
        FS-->>BP: Success
        BP-->>App: bookingId
        App-->>U: Show QR receipt
    end
```

## 11. References

1. Flutter Documentation: https://docs.flutter.dev
2. Flutter State Management Options: https://docs.flutter.dev/data-and-backend/state-mgmt/options
3. Firebase for Flutter: https://firebase.google.com/docs/flutter/setup
4. Firebase Authentication: https://firebase.google.com/docs/auth
5. Cloud Firestore: https://firebase.google.com/docs/firestore
6. Firestore Transactions: https://firebase.google.com/docs/firestore/manage-data/transactions
7. Firebase Storage: https://firebase.google.com/docs/storage
8. pub.dev packages: https://pub.dev
9. Material Design 3: https://m3.material.io
10. GitHub Markdown Guide: https://docs.github.com/en/get-started/writing-on-github
11. Mermaid Diagram Syntax: https://mermaid.js.org
