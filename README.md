# PocketPay

PocketPay is an iOS peer-to-peer (P2P) mobile payments and digital wallet prototype built with SwiftUI and MVVM. It runs offline using local mock payments and pre-seeded Keychain datasets, supporting mock credential and biometric login, a balance dashboard, P2P transfers with a custom shift-register keypad, bill payments with `EventKit` calendar reminders, card wallet management, and profile editing.

## Features

- **Authentication (`LoginView`, `AuthManager`)**: Mock login (`demo` / `password`, 1 s delay) and `LocalAuthentication` biometrics (`Face ID`, `Touch ID`, `Optic ID`, or `Biometrics` label; `"faceid"` / `"touchid"` icons). Starts unauthenticated and restores the Keychain user profile on login.
- **Home Dashboard (`MainTabView`, `HomeView`, `HomeViewModel`)**: Three tabs (**Home**, **Wallet**, **Profile**). `HomeView` displays a greeting, avatar initial, `BalanceCard` (`$1,250.00` default) with show/hide mask (`••••••`), **Send Money** and **Pay Bill** sheets, and up to 5 recent transactions.
- **P2P Transfers (`TransferView`, `TransferViewModel`, `PaymentManager`)**: Searches 10 mock contacts (2 favorites) by name/phone (300 ms debounce), enters amounts on a 3x4 shift-register cents-first keypad (`0.00` -> `0.01` -> `0.15` -> `1.50`; `.` disabled) with an optional note, validates auth/balance (`amount > 0`, `balance >= amount`, `!isProcessing`), calls `StripeManager`, records the `Transaction`, and deducts funds.
- **Bill Payments & Calendar Reminders (`AddPaymentView`, `ServicesViewModel`, `CalendarManager`)**: Caret-stable `DecimalField` charging via `PaymentManager.payBusiness`. Optional recurring toggle saves a `RecurringPayment` (`Utilities`, `Rent`, `Subscription`, `Person to Person`, `General`; `Weekly`, `Bi-Weekly`, `Monthly`, `Quarterly`, `Yearly`). Optional "Add to Calendar" calls `EKEventStore.requestFullAccessToEvents()` and saves an all-day recurring `EKEvent` with an `EKAlarm` 1–3 days before due.
- **Wallet (`WalletView`, `AddCardView`, `WalletViewModel`)**: Paginated card carousel and list (3 mock cards: Visa, Mastercard, Amex) enforcing a single default card. `AddCardView` shows a live `CardPreview` and validates 15–16 digit card numbers, 2-digit month (`<= 12`) and year, 3–4 digit CVV, holder name, 5 brands, and 6 themes.
- **Profile (`ProfileView`)**: Edits `fullName`, `email`, `phoneNumber`, and `mailingAddress` via `AuthManager.updateProfile(_:)`, and logs out without clearing Keychain data.
- **Standalone Views (`HistoryView`, `TransactionDetailView`, `ServicesView`)**: `HistoryView` (date-grouped transactions, `TransactionCategory` filter chips, `TransactionDetailView` sheet) and `ServicesView` (`totalMonthlyRecurring` summary, 7-day due-soon cards, active bills) in `PocketPay/View/`.

## Privacy & Network Behaviour

- **Zero Network Traffic**: No `URLSession` or network calls exist; auth (1 s) and mock charges (2 s, 90% approval via `RandomPaymentOutcome`) use `Task.sleep`, and `APIKeys.stripePublishableKey` / `backendURL` are unused placeholders.
- **Keychain Storage**: `KeychainManager` stores JSON-encoded `Codable` values (`service = "com.pocketpay.keychain"`, `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`) under `com.pocketpay.current_user` (profile/balance), `com.pocketpay.transactions` (12 mock transactions), `com.pocketpay.payment_methods` (3 mock cards), and `com.pocketpay.recurring_payments` (9 mock bills).
- **Card Data Minimization**: `PaymentMethod` stores only `last4Digits`, `cardBrand`, `expiryDate` (`MM/YY`), `cardHolderName`, `colorTheme`, and `isDefault`; full card numbers and CVVs are discarded.
- **Permissions & Logging**: `INFOPLIST_KEY_NSCalendarsFullAccessUsageDescription` is declared in `project.pbxproj` and requested for calendar reminders. `LoginView` calls `LAContext.canEvaluatePolicy` on render (`isBiometricAvailable`, `biometricType`) and `evaluatePolicy` on tap. `CalendarManager` and `KeychainManager` log status via `os.Logger` (`"com.pocketpay"`) without logging PII or payloads.

## Tech Stack

| Component | Configuration / Framework |
| --- | --- |
| **Language** | Swift (`SWIFT_VERSION = 5.0`, `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`) |
| **UI** | SwiftUI, UIKit (`UIKeyboardType`, `UIColor`), SF Symbols (no third-party packages) |
| **Architecture** | MVVM with protocol-injected services and repositories |
| **Concurrency** | Swift Concurrency (`async`/`await`, `@MainActor`) and `Combine` |
| **Frameworks** | `LocalAuthentication`, `Security` (Keychain), `EventKit`, `os` (`Logger`) |
| **Testing** | Swift `Testing` (`import Testing`, `@Test`, `#expect`, `@Suite(.serialized)`) |
| **Deployment** | `objectVersion = 77`, `CreatedOnToolsVersion = 26.2`, `IPHONEOS_DEPLOYMENT_TARGET = 26.2` (`MACOSX_DEPLOYMENT_TARGET` / `XROS_DEPLOYMENT_TARGET` also `26.2`; UIKit restricts builds to iOS / iOS Simulator) |

## Requirements

- **Xcode & SDK**: An Xcode release that includes the iOS 26.2 SDK (the project also uses `objectVersion = 77` / `PBXFileSystemSynchronizedRootGroup`, which needs Xcode 16 or later) (`IPHONEOS_DEPLOYMENT_TARGET = 26.2`). Lower deployment targets in `project.pbxproj` for earlier iOS 17+ SDKs.
- **Code Signing**: `project.pbxproj` sets `CODE_SIGN_STYLE = Automatic`, `ENABLE_APP_SANDBOX = YES`, and `REGISTER_APP_GROUPS = YES`. In Xcode, select your Development Team in **Signing & Capabilities** and, if needed, change the bundle identifiers or App Group settings. For CLI simulator builds/tests, pass `CODE_SIGNING_ALLOWED=NO`.

## Build, Run, Test & Lint Commands

- **Xcode**: `open PocketPay.xcodeproj` (`Cmd+R` to run, `Cmd+U` to test).
- **CLI Build & Test**: `xcshareddata/` is gitignored (no shared `.xcscheme` committed), but `xcodebuild` synthesizes the `PocketPay` scheme automatically from `project.pbxproj`. `PocketPayTests/PocketPayTests.swift` runs 9 unit tests across 3 suites (`PaymentManagerTests`, `StripeOutcomeTests`, `AuthManagerBiometricTests`):

```bash
xcodebuild -project PocketPay.xcodeproj -scheme PocketPay -destination 'platform=iOS Simulator,name=iPhone 16 Pro' CODE_SIGNING_ALLOWED=NO build
xcodebuild -project PocketPay.xcodeproj -scheme PocketPay -destination 'platform=iOS Simulator,name=iPhone 16 Pro' CODE_SIGNING_ALLOWED=NO test
```

- **Lint**: None configured.

## Project Structure

```text
PocketPay/
  PocketPay.xcodeproj/ # Xcode project (PocketPay & PocketPayTests)
  PocketPay/
    App/PocketPayApp.swift # @main root view switcher
    Assets.xcassets/ # AppIcon & AccentColor
    Config/
      APIKeys.swift # API placeholders & mock flag
      Constants.swift # Design tokens & Color(hex:)
    Core/
      AuthManager.swift # Auth, biometrics, user state
      AuthManaging.swift # Auth manager protocol
      CalendarManager.swift # EventKit reminders
      KeychainManager.swift # Codable Keychain wrapper
      PaymentManager.swift # Charge pipeline & ledger
      PaymentMethodRepository.swift # Card Keychain repository
      PaymentProcessing.swift # Payment manager protocol
      StripeManager.swift # Mock gateway (90% approval)
      UserRepository.swift # User Keychain repository
    Model/
      Contact.swift # Contact model & mocks
      PaymentMethod.swift # Card model & mocks
      RecurringPayment.swift # Recurring bill model & mocks
      Transaction.swift # Transaction model & mocks
      User.swift # User model & mock
    Utility/
      CurrencyFormatter.swift # USD & decimal formatters
      DecimalField.swift # Stable-caret decimal TextField
    View/
      AddCardView.swift # Add card sheet
      AddPaymentView.swift # Bill payment sheet
      HistoryView.swift # History list (unwired)
      HomeView.swift # Home dashboard tab
      LoginView.swift # Login screen
      MainTabView.swift # Root TabView (Home, Wallet, Profile)
      ProfileView.swift # Profile editor & logout
      ScanQRView.swift # QR placeholder (unwired)
      ServicesView.swift # Recurring bills view (unwired)
      TransactionDetailView.swift # Transaction detail sheet
      TransferView.swift # P2P transfer sheet
      WalletView.swift # Card carousel & list
    ViewModel/
      HomeViewModel.swift # Greeting & balance snapshot
      ServicesViewModel.swift # Recurring bills & form state
      TransferViewModel.swift # Contact search & keypad state
      WalletViewModel.swift # Wallet state & default rules
  PocketPayTests/PocketPayTests.swift # 9 Swift Testing unit tests
  STRIPE_INTEGRATION.md # Draft Stripe guide (out of sync)
```

## Key Design Decisions

- **Protocol Boundaries**: Core protocols (`AuthManaging`, `PaymentProcessing`, `PaymentGateway`, `PaymentMethodRepository`, `UserRepository`, `PaymentOutcomeDeciding`) default to shared singletons or default production implementations (`KeychainUserRepository()`, `KeychainPaymentMethodRepository()`, `RandomPaymentOutcome()`); `PocketPayTests` defines doubles only for `AuthManaging`, `PaymentGateway`, and `PaymentOutcomeDeciding`.
- **Centralized User Writer**: `AuthManager` is the sole writer to `UserRepository` (`updateBalance(by:)`, `updateProfile(_:)`).
- **Client-Side Secret Separation**: `APIKeys.swift` defines only `stripePublishableKey`, `backendURL`, and `useMockPayments` (no secret key in client code).

## Known Limitations

- **Stripe Not Integrated**: No Stripe package is linked in `project.pbxproj`, and `StripeManager.processPayment(amount:)` returns `false` when `APIKeys.useMockPayments` is `false` (`STRIPE_INTEGRATION.md` also references non-existent `APIKeys.stripeSecretKey` and `StripeManager.preparePaymentSheet()`).
- **Unwired Views & Dead Actions**: `HistoryView`, `ServicesView`, and `ScanQRView` (`"Feature Coming Soon"` placeholder without `AVFoundation`) are not connected to `MainTabView` or `HomeView` (`HomeViewModel.showingHistoryView` / `showingScanQRView` are unused). In `ServicesView`, `.navigationDestination(for: RecurringPayment.self)` registers `RecurringPaymentDetailView`, but `DuePaymentCard` and `RecurringPaymentRow` have no `NavigationLink(value:)`, and `RecurringPaymentRow.toggleAction` / `CategoriesSection.selectedAction` are no-ops. `PaymentManager.makeDonation(to:amount:)` is only called in tests.
- **Unlinked Recurring Transactions**: `TransactionDetailView` shows frequency, next due date, and `"Stop Recurring Payment"` only if `transaction.recurringPaymentId` matches a `RecurringPayment.id` in `ServicesViewModel`, which never happens (`Transaction.mockTransactions` uses random UUIDs and `PaymentManager.payBusiness` sets `recurringPaymentId: nil`).
- **Ignored Bill Form Inputs**: `ServicesViewModel.payOneTimeBill()` ignores `viewModel.nextPaymentDate` (`"Next Payment Date"` picker), always using `selectedFrequency.nextDate(from: Date())`, and `PaymentManager.payBusiness` hardcodes `category: .general` on recorded `Transaction` items instead of `viewModel.selectedCategory` (saved only on `RecurringPayment`).
- **Stale `HomeView` Snapshot**: `HomeViewModel.loadData()` copies one-time snapshots of `currentUser` and `recentTransactions` instead of subscribing to `AuthManager.$currentUser` or `PaymentManager.$transactions`. Since `HomeView` calls `loadData()` only in `.onAppear` (not on `TransferView` or `AddPaymentView` dismissal), balance and transactions stay stale after a payment until switching tabs.
- **Biometrics**: `project.pbxproj` omits `INFOPLIST_KEY_NSFaceIDUsageDescription` (required on Face ID / Optic ID hardware), `AuthManager.authenticateWithBiometrics()` uses `.deviceOwnerAuthenticationWithBiometrics` (no passcode fallback; `LAError.userFallback` fails in `catch`), and `AuthManager.biometryAccessControl()` is unused.
- **Disconnected Wallet & Auto-Pay**: Charges deduct only from `currentUser.balance` (ignoring `PaymentMethod` cards), and `RecurringPayment.autoPayEnabled` has no scheduler.
- **Platform & Test Coupling**: Unguarded UIKit APIs (`UIKeyboardType`, `UIColor`) block native `macosx` builds despite `SUPPORTED_PLATFORMS`. In tests, `PaymentManager` calls `KeychainManager` directly and `StripeOutcomeTests` incurs the 2 s `Task.sleep` in `StripeManager.shared`.

## License

MIT
