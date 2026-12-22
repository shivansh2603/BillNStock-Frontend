# Bill & Stock

A Flutter app for shops that sell by weight. Owners keep a price list, make a bill for each customer, and see who still owes them money.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_3.10+-0175C2?style=flat-square&logo=dart&logoColor=white)
![Provider](https://img.shields.io/badge/State-Provider-555?style=flat-square)

## What it does

- **Price list:** add products with a price per kg or per 100 g, and change prices later.
- **Billing:** enter a customer's name and mobile number, then add items in kilograms or grams. Totals update as you go.
- **Discounts and part payments:** apply a percentage or flat discount, enter what the customer paid, and the app works out what's left.
- **Customer history:** see the total, paid and remaining amount for every customer, open their past bills, and settle what's due.
- **Accounts:** sign up and sign in, with checks for taken usernames and mobile numbers while you type. You stay signed in between launches.

## How it's built

| Part | Used for |
| :-- | :-- |
| [Provider](https://pub.dev/packages/provider) | State. Each screen has its own `ChangeNotifier`, kept apart from the widgets |
| [http](https://pub.dev/packages/http) | REST calls, all through one `ApiServices` class that returns a success or a failure |
| [shared_preferences](https://pub.dev/packages/shared_preferences) | The saved session |
| [Lottie](https://pub.dev/packages/lottie) and [EasyLoading](https://pub.dev/packages/flutter_easyloading) | The loading animation |

```text
lib/
├── main.dart          App theme and loading overlay
├── api/               Endpoints, HTTP client and result types
├── auth/              Sign in and sign up
├── model/             Customers, products and bills
├── presentation/
│   ├── home_screen.dart
│   ├── inventory/     Price list
│   ├── bill/          New bill and bill summary
│   └── history/       Customers and their past bills
└── helper/            Preferences, formatting and shared widgets
```

## Run it

You need a Flutter version that includes Dart 3.10.1 or newer, and a backend that provides the endpoints below. The backend isn't part of this repository.

1. Get the code and its packages:

   ```sh
   git clone https://github.com/shivansh2603/BillNStock-Frontend.git
   cd BillNStock-Frontend
   flutter pub get
   ```

2. In `lib/api/ApiManager.dart`, set `BaseUrl.local` to your server's address, ending with `/`.
3. Start the app:

   ```sh
   flutter run
   ```

<details>
<summary><b>Endpoints the app calls</b></summary>

| Method | Path | Purpose |
| :-- | :-- | :-- |
| POST | `auth/register` | Create an account |
| POST | `auth/login` | Sign in and get a token |
| GET | `auth/validate-username` | Check if a username is free |
| GET | `auth/validate-contact-number` | Check if a mobile number is free |
| GET | `api/products/user/{userId}` | List products |
| POST | `api/products/save` | Add a product |
| PUT | `api/products/update/{productId}` | Change a price |
| POST | `api/customers/save` | Find or add a customer |
| GET | `api/customers/customerListByUser/{userId}` | List customers with their balances |
| GET | `api/customers/details/{customerId}` | Get a customer's bills |
| POST | `api/bills/save` | Save a bill |
| PUT | `api/bills/pay-remaining/{customerId}` | Record a payment |

</details>

## Not built yet

- Stock quantities (the inventory holds products and prices for now)
- Deleting products
- Automated tests

---

Made by [Shivansh Prasad](https://github.com/shivansh2603)
