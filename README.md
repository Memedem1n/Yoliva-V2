# Yoliva

A native iOS app for intercity ride sharing in Türkiye, built with SwiftUI.

Yoliva pairs drivers and passengers on long-distance routes (for example Istanbul to Ankara) and puts trust first: verified identities, bounded prices and a women-only mode. This repository contains the iOS client. It currently runs on a mock data layer, so every screen can be explored without a backend. The interface is in Turkish.

## Features

- **Search and book:** route search, trip cards with driver rating and car model, trip details and a booking confirmation sheet
- **Publish a trip:** a publishing flow with a price lock that keeps fares inside a recommended range
- **Ladies Only mode:** trips that only verified women can see and book, with its own accent color across the UI
- **My rides:** ticket cards and a boarding QR code for each booking
- **Inbox:** a conversation list and chat detail screens
- **Profile and verification center:** national ID, driving licence, criminal-record certificate and vehicle registration steps, with Face ID protection for sensitive areas
- **Design system:** glassmorphism cards, a mesh-gradient background, custom buttons and inputs, and a floating tab bar

## Architecture

```text
mobile/ios/Yoliva/Yoliva
├── Core
│   ├── DesignSystem   # AppTheme, components, view modifiers
│   ├── Navigation     # AppRouter (NavigationStack + NavigationPath)
│   ├── Network        # NetworkManager (async/await, URLSession), MockDataLoader
│   ├── Security       # KeychainManager
│   └── State          # SessionManager
├── Features
│   ├── Auth           # splash, login, register
│   ├── Home
│   ├── Search         # route search, results, trip cards
│   ├── TripDetail     # trip details, booking confirmation
│   ├── Publish        # publish a trip
│   ├── MyRides        # tickets, boarding QR
│   ├── Inbox          # conversations, chat
│   ├── Profile        # profile, verification center
│   └── Main           # tab container
└── Resources/Mocks    # Trips.json, Bookings.json, Users.json
```

- SwiftUI with a view model per feature
- Routing through a single `AppRouter` built on `NavigationStack`
- Session tokens kept in the Keychain rather than `UserDefaults`
- Mock JSON data behind `MockDataLoader`, ready to be replaced by a real API in `NetworkManager`

## Requirements

- iOS 17.0 or later
- Xcode 15 or later
- [XcodeGen](https://github.com/yonaskolb/XcodeGen), because the Xcode project is generated from `project.yml`

## Getting started

```bash
git clone https://github.com/Memedem1n/Yoliva-V2.git
cd Yoliva-V2/mobile/ios/Yoliva
xcodegen generate
open Yoliva.xcodeproj
```

Pick an iPhone simulator and run the `Yoliva` scheme.

## Continuous integration

`.github/workflows/ios-build.yml` generates the project with XcodeGen and builds an unsigned `.ipa` on a macOS runner for every push to `master`. Sample builds are kept in `builds/`.

## Built with an AI agent workflow

The app was built with a three-agent workflow that is documented in `.gemini/`:

| Agent | Responsibility |
|---|---|
| Architect | Entities, use cases, state and the module layout. Writes no UI code. |
| UI/UX coder | SwiftUI views and the design system. Writes no business logic. |
| QA and security | Reviews the work against OWASP MASVS Level 2 and checks state handling and error paths. |

The business rules the agents follow (price lock, Ladies Only mode, identity verification, intercity matching) are in `.gemini/skills/yoliva-business-rules.md`.

## Status

Prototype. The UI flows run on mock data; a production backend, payments and real document verification are not part of this repository.
