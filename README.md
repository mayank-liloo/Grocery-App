# Mini Grocery Delivery App (Blinkit Style)

This is a native Android application built with Kotlin and XML layouts, replicating the core functionalities of a Blinkit-style grocery delivery app.

## Features Implemented
* **Login / OTP Verification:** Mobile number input with a mock OTP validation (Use `1234`).
* **Home Screen:** Browse a catalog of mock products categorized by type. Includes dynamic UI for adding items.
* **Add to Cart functionality:** Increase/decrease quantities dynamically from the product list and the cart screen.
* **Persistent Cart (Room DB):** Cart data is saved locally using Android Room Database.
* **Cart Summary:** Reactive calculations for Item Totals and Grand Totals.
* **Checkout Screen:** Delivery address validation and payment method selection (Online/COD).
* **Order Success Screen:** Generates a mock Order ID with estimated delivery time and automatically clears the user's cart.

## Tech Stack & Architecture
* **Language:** Kotlin
* **UI:** XML Layouts & Material Components
* **Architecture:** MVVM (Model-View-ViewModel)
* **Local Database:** Room Database & KSP (Kotlin Symbol Processing)
* **Asynchrony:** Kotlin Coroutines & StateFlow for reactive UI updates
* **Image Loading:** Glide
* **RecyclerViews:** For rendering categories, products, and cart items.

## How to Run the App
1. Clone this repository to your local machine.
2. Open the project in **Android Studio** (Koala or newer recommended).
3. Allow Gradle to sync dependencies (Room, Coroutines, Glide).
4. Run the application on an emulator or a physical device running Android 8.0 (API 26) or higher.
5. Use `1234` as the OTP during the login phase to access the Home screen.

---
*Developed as part of the OceanX Agency Kotlin Android Assignment.*
