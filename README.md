# CuaHangOnline · Android Shopping App

A Vietnamese shopping client built with Java and Android XML layouts. Customers can browse products by category, filter listings, manage a cart and follow orders through confirmation and delivery.

## App artwork

<p><img src="app/src/main/res/drawable-v24/logo_thoitrang.jpg" alt="Splash screen artwork" width="30%"> <img src="app/src/main/res/drawable-v24/newadv.jpg" alt="New products promotional artwork" width="55%"></p>

These resources appear in the [splash layout](app/src/main/res/layout/activity_splash_activity.xml) and [new products layout](app/src/main/res/layout/item_sanphammoinhat.xml).

## Run in Android Studio

1. Open the repository root in Android Studio and sync the Gradle project.
2. Install Android SDK Platform 30, the compile target in [app/build.gradle](app/build.gradle). The minimum SDK is 19.
3. Review [Server.java](app/src/main/java/com/example/cuahangonline/ultil/Server.java) and [ApiService.java](app/src/main/java/com/example/cuahangonline/ultil/ApiService.java). Update the backend addresses for your emulator or device. Some fragments also contain direct HTTP URLs.
4. Select the `app` configuration and run it on a device or emulator. Live product and order data require a compatible backend.

## Code guide

Start at [MainActivity](app/src/main/java/com/example/cuahangonline/activity/MainActivity.java). [Fragments](app/src/main/java/com/example/cuahangonline/Fragment) handle catalog, account and order views. [Adapters](app/src/main/java/com/example/cuahangonline/Adapter) bind records to list items. The app uses Volley for requests and Picasso for images.
