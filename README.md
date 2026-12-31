# SewaGo — Car Rental Booking App

> INFO 4335 Mobile Application Development | Final Group Project | Semester 1, 2026/2027
> Kulliyyah of Information and Communication Technology, IIUM

---

## 1. Group Members

| No | Full Name | Matric No. | Role | Module Owned |
|----|-----------|------------|------|--------------|
| 1 | Farhan Affan bin S Salahudin | 2310215 | **A — Authentication & Profile Lead** | Login/Register, User Profile, Driving Licence Upload, Firebase setup, App Navigation & Theme |
| 2 | Mohamad Fazwan bin Fadzli | 2317181 | **B — Car Catalogue Lead** | Car Listing, Search & Filter, Car Details, Admin Car Management (Add/Edit/Delete + image upload) |
| 3 | Idham Zakwan bin Mat Yazi | 2318121 | **C — Booking & Reservation Lead** | Date Selection, Price Calculation, Double-booking Prevention, My Bookings, QR Receipt |

### Task Division

| Task | Farhan (A) | Fazwan (B) | Idham (C) |
|------|:----------:|:----------:|:---------:|
| Firebase project & app setup | ✅ | | |
| go_router navigation & app theme | ✅ | | |
| Firebase Authentication (email/password) | ✅ | | |
| Register / Login / Forgot Password screens | ✅ | | |
| Profile screen + profile photo & licence upload (Storage) | ✅ | | |
| `AuthProvider` / `UserProvider` | ✅ | | |
| Car listing screen (GridView) | | ✅ | |
| Search & filter (type, price, seats, transmission) | | ✅ | |
| Car detail screen with image gallery | | ✅ | |
| Admin: add / edit / delete car + image upload (Storage) | | ✅ | |
| `CarProvider` + `cars` Firestore collection | | ✅ | |
| Booking form (pickup/return date, location) | | | ✅ |
| Total price calculation | | | ✅ |
| Overlapping booking check | | | ✅ |
| My Bookings screen (status, cancel) | | | ✅ |
| QR booking receipt | | | ✅ |
| `BookingProvider` + `bookings` Firestore collection | | | ✅ |
| README, testing & integration | ✅ | ✅ | ✅ |

---

## 2. Project Title

**SewaGo: A Mobile Car Rental Booking Application for Students and Local Travellers**

---

## 3. Introduction

### Problem Statement
Renting a car in Malaysia, especially for university students, is still largely handled through WhatsApp messages, phone calls, and social media posts. This creates several problems:

- **No real-time availability.** Customers must message the owner to ask whether a car is free on a certain date, and often wait hours for a reply.
- **Double bookings.** Owners who track bookings manually (in notebooks or chat history) sometimes promise the same car to two customers.
- **Unclear pricing.** Customers have to calculate the total cost themselves, which leads to disputes.
- **Scattered records.** Neither the customer nor the owner has a clean history of past and upcoming bookings.

### Motivation
Many IIUM students rent cars to go back to their hometowns, attend events, or travel during semester breaks. A simple, dedicated booking app removes the back-and-forth messaging and gives both customers and rental owners a reliable record of every booking.

### Relevance
SewaGo falls under the **Business** and **Tourism** domains. It digitises a common small-business process using Flutter and Firebase. The app is Shariah-compliant: pricing is transparent with no hidden fees, payment is not interest-based, and all content and imagery are appropriate.

---

## 4. Objectives

1. To allow users to **register and log in securely** using Firebase Authentication.
2. To display **all available cars** with images, specifications, and daily rental price, with search and filtering by at least **four criteria** (car type, price range, seats, transmission).
3. To allow users to **book a car for a chosen date range** and see the **total price calculated automatically** before confirming.
4. To **prevent double bookings** by rejecting any booking whose dates overlap with an existing confirmed booking for the same car.
5. To let users **view, track, and cancel** their bookings, and show a **QR code receipt** for each confirmed booking.
6. To allow an admin to **add, edit, and delete cars**, including uploading car images to Firebase Storage.

---

## 5. Target Users

### Primary Users — Customers
- IIUM students and university students in the Klang Valley who need a car for short trips, balik kampung, or events.
- Local travellers and families looking for an affordable daily rental.

### Secondary Users — Admin / Rental Owner
- Small car rental business owners who need to manage their fleet and see incoming bookings without tracking them manually.

---

## 6. Features & Functionalities

### Module A — Authentication & Profile (Farhan)
| Feature | Description | Key Widgets / Components |
|---------|-------------|--------------------------|
| Register | Create account with name, email, phone, password; form validation | `Form`, `TextFormField`, validators |
| Login | Email/password login; error messages for wrong credentials | `Form`, `ElevatedButton`, `SnackBar` |
| Forgot Password | Sends reset email via Firebase Auth | `TextFormField`, `AlertDialog` |
| Profile | View/edit name and phone; upload profile photo | `CircleAvatar`, `image_picker` |
| Driving Licence Upload | Upload a photo of driving licence, required before first booking | `image_picker`, Firebase Storage |
| Navigation & Theme | Bottom navigation bar, go_router routes, consistent colour scheme | `go_router`, `ThemeData`, `NavigationBar` |

### Module B — Car Catalogue (Fazwan)
| Feature | Description | Key Widgets / Components |
|---------|-------------|--------------------------|
| Car Listing | Grid of cars with image, name, price per day | `GridView.builder`, `Card`, `cached_network_image` |
| Search | Search cars by name/brand | `TextField`, `SearchBar` |
| Filter | Filter by type (Sedan, Hatchback, MPV, SUV), price range, seats, transmission | `ChoiceChip`, `RangeSlider`, `BottomSheet` |
| Car Details | Image gallery, specs (seats, fuel, transmission), price, "Book Now" button | `PageView`, `Row`, `Column`, `Icon` |
| Admin: Manage Cars | Add/edit/delete car with form + multiple image upload | `Form`, `image_picker`, Firebase Storage |

### Module C — Booking & Reservation (Idham)
| Feature | Description | Key Widgets / Components |
|---------|-------------|--------------------------|
| Select Dates | Pick pickup and return dates; booked dates are greyed out | `table_calendar` |
| Booking Form | Pickup location, time, notes; validation | `Form`, `DropdownButtonFormField`, `TimePicker` |
| Price Summary | Days × price per day = total, shown before confirming | `ListTile`, `intl` (currency/date formatting) |
| Double-booking Check | Query Firestore for overlapping bookings before saving | Firestore query |
| My Bookings | Tabs for Upcoming / Completed / Cancelled; cancel upcoming bookings | `TabBar`, `ListView.builder` |
| QR Receipt | QR code containing booking ID for pickup verification | `qr_flutter` |

### Payment Note
Payment is **simulated** ("Pay at counter" / mock confirmation). No real payment gateway is used, and no interest-based late charges are applied.

---

## 7. UI Mock-up

High-fidelity mock-ups of the 8 key screens. Theme: navy (`#0F1B3D`) and orange (`#C2410C`), font Plus Jakarta Sans, Material Design 3 components.

<table>
<tr>
<td align="center"><img src="docs/mockups/01_login.png" width="200" alt="1. Login"><br><b>1. Login</b></td>
<td align="center"><img src="docs/mockups/02_home.png" width="200" alt="2. Home / Car Listing"><br><b>2. Home / Car Listing</b></td>
<td align="center"><img src="docs/mockups/03_car_details.png" width="200" alt="3. Car Details"><br><b>3. Car Details</b></td>
<td align="center"><img src="docs/mockups/04_booking.png" width="200" alt="4. Booking"><br><b>4. Booking</b></td>
</tr>
<tr>
<td align="center"><img src="docs/mockups/05_my_bookings.png" width="200" alt="5. My Bookings"><br><b>5. My Bookings</b></td>
<td align="center"><img src="docs/mockups/06_qr_receipt.png" width="200" alt="6. QR Receipt"><br><b>6. QR Receipt</b></td>
<td align="center"><img src="docs/mockups/07_profile.png" width="200" alt="7. Profile"><br><b>7. Profile</b></td>
<td align="center"><img src="docs/mockups/08_admin_add_car.png" width="200" alt="8. Admin: Add Car"><br><b>8. Admin: Add Car</b></td>
</tr>
</table>

| Screen | Owner | Description |
|--------|-------|-------------|
| 1. Login | Farhan (A) | Email/password login with validation, link to Register and Forgot Password |
| 2. Home / Car Listing | Fazwan (B) | Search bar, filter button, category chips, GridView of available cars |
| 3. Car Details | Fazwan (B) | Image gallery, specs (seats, transmission, fuel, luggage), description, pickup location, Book Now |
| 4. Booking | Idham (C) | Calendar with booked dates blocked, pickup location and time, automatic total price |
| 5. My Bookings | Idham (C) | Tabs for Upcoming / Completed / Cancelled, status badges, View QR and Cancel |
| 6. QR Receipt | Idham (C) | QR code with booking ID and full booking summary for pickup verification |
| 7. Profile | Farhan (A) | Profile photo, driving licence upload and status, edit profile, admin access, logout |
| 8. Admin: Add Car | Fazwan (B) | Car form with multiple image upload, type, seats, transmission, price, description |

---

## 8. Architecture / Technical Design

### Tech Stack
| Layer | Technology |
|-------|------------|
| Framework | Flutter (Dart), Material Design 3 |
| State Management | **Provider** (`ChangeNotifier`) |
| Navigation | **go_router** (named routes + auth redirect) |
| Backend | Firebase Authentication, Cloud Firestore, Firebase Storage |

### Why Provider?
Provider is officially recommended in the Flutter docs, is simple enough for all three members to learn quickly, and lets each module own its own `ChangeNotifier` (`AuthProvider`, `CarProvider`, `BookingProvider`) so members can work in parallel without conflicting.

### External Packages (pub.dev)
| Package | Purpose | Module |
|---------|---------|--------|
| `provider` | State management | All |
| `go_router` | Navigation & routing | A |
| `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage` | Firebase services | All |
| `image_picker` | Pick images from gallery/camera | A, B |
| `cached_network_image` | Load & cache car images | B |
| `table_calendar` | Booking calendar with blocked dates | C |
| `qr_flutter` | Generate QR receipt | C |
| `intl` | Date & currency formatting | C |

### Folder Structure
```
lib/
├── main.dart
├── app.dart                    # MaterialApp.router + theme
├── core/
│   ├── router/app_router.dart  # go_router config (A)
│   ├── theme/app_theme.dart    # colours, text styles (A)
│   └── utils/validators.dart   # shared form validators
├── models/
│   ├── user_model.dart
│   ├── car_model.dart
│   └── booking_model.dart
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
│   ├── auth/      login, register, forgot_password      (A)
│   ├── profile/   profile, edit_profile                 (A)
│   ├── cars/      car_list, car_detail                  (B)
│   ├── admin/     manage_cars, car_form                 (B)
│   └── booking/   booking_form, my_bookings, receipt    (C)
└── widgets/
    ├── car_card.dart
    ├── booking_card.dart
    ├── primary_button.dart
    └── custom_text_field.dart
```

### Widget Tree (simplified)
```
SewaGoApp (MultiProvider)
└── MaterialApp.router (go_router)
    ├── /login            → LoginScreen
    ├── /register         → RegisterScreen
    └── ShellRoute        → MainShell (NavigationBar)
        ├── /home         → CarListScreen
        │   └── /car/:id  → CarDetailScreen
        │       └── /book/:id → BookingFormScreen
        ├── /bookings     → MyBookingsScreen
        │   └── /receipt/:id → ReceiptScreen
        └── /profile      → ProfileScreen
            └── /admin/cars → ManageCarsScreen (admin only)
```

---

## 9. Data Model

Firestore uses three top-level collections.

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : makes
    CARS  ||--o{ BOOKINGS : "is booked in"

    USERS {
        string uid PK
        string name
        string email
        string phone
        string photoUrl
        string licenceUrl
        string role "customer | admin"
        timestamp createdAt
    }
    CARS {
        string carId PK
        string name
        string brand
        string type "Sedan | Hatchback | MPV | SUV"
        int seats
        string transmission "Auto | Manual"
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
        int totalDays
        double totalPrice
        string status "pending | confirmed | completed | cancelled"
        timestamp createdAt
    }
```

### Firestore Structure
```
users/{uid}
cars/{carId}
bookings/{bookingId}
```

### Firebase Storage Structure
```
users/{uid}/profile.jpg
users/{uid}/licence.jpg
cars/{carId}/{imageIndex}.jpg
```

### Double-booking Rule
A new booking for a car is rejected if any existing booking for the same `carId` with status `confirmed` or `pending` satisfies:

```
existing.pickupDate <= new.returnDate  AND  existing.returnDate >= new.pickupDate
```

---

## 10. Flowchart / Sequence Diagram

### User Navigation Flow
```mermaid
flowchart TD
    A([App Launch]) --> B{Logged in?}
    B -- No --> C[Login Screen]
    C --> C1[Register]
    C --> C2[Forgot Password]
    C1 --> C
    C -- Success --> D
    B -- Yes --> D[Home: Car Listing]
    D --> E[Search / Filter]
    E --> D
    D --> F[Car Details]
    F --> G{Licence uploaded?}
    G -- No --> H[Profile: Upload Licence]
    H --> F
    G -- Yes --> I[Booking: Select Dates & Location]
    I --> J{Dates available?}
    J -- No --> I
    J -- Yes --> K[Price Summary]
    K --> L[Confirm Booking]
    L --> M[QR Receipt]
    M --> N[My Bookings]
    N --> O{Cancel?}
    O -- Yes --> P[Status = cancelled]
    D --> Q[Profile]
    Q --> R{Admin?}
    R -- Yes --> S[Manage Cars: Add / Edit / Delete]
```

### Booking Sequence Diagram
```mermaid
sequenceDiagram
    actor U as User
    participant App as SewaGo App
    participant BP as BookingProvider
    participant FS as Cloud Firestore

    U->>App: Select car, dates & pickup location
    App->>BP: createBooking(carId, dates)
    BP->>FS: Query bookings where carId = X and status in [pending, confirmed]
    FS-->>BP: Existing bookings
    BP->>BP: Check date overlap
    alt Dates overlap
        BP-->>App: Error: car not available
        App-->>U: Show SnackBar "Dates already booked"
    else Dates free
        BP->>FS: Add booking document (status: confirmed)
        FS-->>BP: bookingId
        BP-->>App: Booking success
        App-->>U: Show QR receipt
    end
```

---

## 11. References

1. Flutter Documentation — https://docs.flutter.dev
2. Flutter State Management Options — https://docs.flutter.dev/data-and-backend/state-mgmt/options
3. Firebase for Flutter — https://firebase.google.com/docs/flutter/setup
4. Firebase Authentication — https://firebase.google.com/docs/auth
5. Cloud Firestore — https://firebase.google.com/docs/firestore
6. Firebase Storage — https://firebase.google.com/docs/storage
7. pub.dev packages: [provider](https://pub.dev/packages/provider), [go_router](https://pub.dev/packages/go_router), [image_picker](https://pub.dev/packages/image_picker), [table_calendar](https://pub.dev/packages/table_calendar), [qr_flutter](https://pub.dev/packages/qr_flutter), [intl](https://pub.dev/packages/intl), [cached_network_image](https://pub.dev/packages/cached_network_image)
8. Material Design 3 — https://m3.material.io
9. GitHub Markdown Guide — https://docs.github.com/en/get-started/writing-on-github
10. Mermaid Diagram Syntax — https://mermaid.js.org
