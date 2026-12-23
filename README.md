# CuaHangOnline · Android Shopping App

CuaHangOnline is the Vietnamese Android client for [**ecommerce-web-app**](https://github.com/kgsonhai/ecommerce-web-app). Customers can browse shoes, check stock, read reviews and place orders from their phones. Store staff can then find those orders in the web dashboard. Both applications use the same MySQL store through PHP.

## Screenshots

**Home and account** · Guest navigation, new arrivals and the signed-in menu.

![Three Android screens showing the navigation drawer, new products and account options](docs/images/home-and-account.png)

**Shopping and orders** · Browse brands, choose a quantity and review a confirmed purchase.

![Three Android screens showing the shoe catalog, product details and confirmed orders](docs/images/catalog-and-orders.png)

*Original Android screenshots from figures 22 and 23 of the project report.*

## Customer features

| Screen | What customers can do |
| --- | --- |
| Home and catalog | See the six newest products, browse by category or brand, search by name and load more results. |
| Filters | Narrow results by price range, color, size, discount and stock criteria. |
| Product details | Check the price, description and available quantity, read comments, and submit a rating with a review. |
| Account | Register, sign in, update contact and delivery information, change the profile picture and sign out. |
| Cart and checkout | Adjust quantities, remove items, review the total and submit the recipient's name, phone number and shipping address. Signed-in customers can save their cart on the server. |
| Purchases | Browse pending, confirmed, shipping, delivered and cancelled items. Cancel a pending or confirmed item, or reopen a cancelled product to buy it again. |
| Store contact | View the store location on Google Maps, open the phone dialer or follow the store website link. |

## How the Android and web apps connect

The Android app sends HTTP requests to [PHP scripts in the web repository](https://github.com/kgsonhai/ecommerce-web-app/tree/main/admin). The same directory also contains the staff dashboard. MySQL credentials stay on the PHP server. The phone needs the server URL and access to the product images.

```mermaid
flowchart TD
    Android[Android app] -->|Volley and Retrofit| PHP[PHP API in admin/]
    Android -->|Picasso| Images[Product and profile images]
    PHP --> DB[(MySQL)]
    Store[Web storefront] --> DB
    Staff[Web dashboard] --> DB
```

### API reference

Paths below are relative to the web project's `admin/` directory. Volley handles catalog and order requests. Retrofit sends the profile picture as a multipart upload. Most read endpoints return JSON, while some writes return a numeric ID or a success flag.

| Operation | PHP endpoints |
| --- | --- |
| Home and categories | `getspmoinhat.php`, `getloaisp.php`, `getDanhMuc.php` |
| Browse and search | `getsanpham.php`, `getSanPhamtheoDanhmuc.php`, `getSanPhamTimKiem.php`, `getFilter.php` |
| Counts and stock | `getCountField.php`, `getCountFilter.php`, `getCountSP.php` |
| Accounts and photos | `postDangKy.php`, `getUsername.php`, `updateInforAC.php`, `updateImageAC.php` |
| Product reviews | `getCommnent.php`, `postComment.php` |
| Cart | `getGioHang.php`, `pushGioHang.php`, `xoaGioHang.php` |
| Checkout | `postDonHang.php`, `postChiTietDonHang.php` |
| Purchase history and cancellation | `getDataDonHang.php`, `updateStatus.php` |

### From checkout to the web dashboard

1. [Checkout](app/src/main/java/com/example/cuahangonline/activity/ThanhToan_Activity.java) posts the customer ID, delivery details and total to [postDonHang.php](https://github.com/kgsonhai/ecommerce-web-app/blob/main/admin/postDonHang.php). PHP creates a row in `dat_hang` and returns its ID.
2. The app sends that ID with each product ID, quantity and unit price in a JSON array under the form field `json`. [postChiTietDonHang.php](https://github.com/kgsonhai/ecommerce-web-app/blob/main/admin/postChiTietDonHang.php) inserts the order lines into `dat_hang_details` and decrements `sanpham.SLsanpham`.
3. Staff can inspect the purchase in [web order management](https://github.com/kgsonhai/ecommerce-web-app/blob/main/admin/donhang.php). The [Android order tabs](app/src/main/java/com/example/cuahangonline/Fragment/ViewPagerAdapter.java) filter by customer and **line-item status** (`dat_hang_details.tinhtrang`). The web order header has a separate `dat_hang.status` field.

If the dashboard shows an order with no items, check the second request before retrying checkout. The two requests write to the database separately.

## Run locally

### 1. Start the PHP backend

Clone [ecommerce-web-app](https://github.com/kgsonhai/ecommerce-web-app#run-locally) and follow its database setup instructions. You need PHP with MySQLi and a compatible MySQL database with sample products. The web repository includes a schema diagram but no SQL dump. Use a local test database and test accounts.

From the **web repository root**, start the development server and check the home feed in a second terminal.

```bash
php -S 127.0.0.1:8000
```

```bash
curl http://127.0.0.1:8000/admin/getspmoinhat.php
```

Expect a JSON array with fields such as `tensp`, `giasp` and `hinhanhsp`. If you see empty objects like `[{}]` on PHP 8, check the legacy class-name constructors in the [feed handler](https://github.com/kgsonhai/ecommerce-web-app/blob/main/admin/getspmoinhat.php) and similar scripts. They need `__construct` on PHP 8.

### 2. Point Android at the backend

For the standard Android Emulator, replace **`192.168.1.20/shopping/admin`** with **`10.0.2.2:8000/admin`** throughout `app/src/main/java`. This assumes the PHP server was started from the web repository root.

| Location | Emulator value |
| --- | --- |
| [Server.java](app/src/main/java/com/example/cuahangonline/ultil/Server.java) · `localhost` | `10.0.2.2:8000/admin` without a scheme. The code adds `http://`. |
| [ApiService.java](app/src/main/java/com/example/cuahangonline/ultil/ApiService.java) · Retrofit base URL | `http://10.0.2.2:8000/admin/` including the trailing slash. |
| [Activities](app/src/main/java/com/example/cuahangonline/activity/) and [fragments](app/src/main/java/com/example/cuahangonline/Fragment/) | Replace the same prefix in hardcoded image and order-history URLs. |

For a USB-connected Android device with debugging enabled, run `adb reverse tcp:8000 tcp:8000` and use `127.0.0.1:8000/admin` in place of the emulator address. For the map screen, configure your own Google Maps key in the [manifest](app/src/main/AndroidManifest.xml).

### 3. Build and verify

Open the **Android repository root** in Android Studio. The [app module](app/build.gradle) uses Java 8, Android SDK 30, Build Tools 30.0.3 and a minimum API level of 19. The project pins Gradle 6.5 and Android Gradle Plugin 4.1.3. Use a compatible Gradle JDK such as JDK 11, sync the project and run the `app` configuration.

To verify the connection, compare a product's name, price and picture with the web catalog. Place a test order for one unit, then check the web dashboard, the remaining stock and the **Chờ xác nhận** tab on Android.

The current app permits cleartext HTTP for development. Keep the demo on a trusted local connection and use test credentials.
