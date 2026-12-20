# Awesome iOS Development [![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists)

[![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) 
[![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) 
[![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) 
[![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) 
[![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ) <br />
[![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) 
[![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists)

> A curated list of tools, frameworks, libraries, and resources for iOS development — covering Swift, SwiftUI, architecture, testing, performance, and deployment.

## Contents

- [Languages & Core Tools](#languages--core-tools)
- [UI Frameworks](#ui-frameworks)
- [Architecture & Patterns](#architecture--patterns)
- [Networking](#networking)
- [Data Persistence](#data-persistence)
- [Dependency Management](#dependency-management)
- [Testing](#testing)
- [CI/CD & Distribution](#cicd--distribution)
- [Performance & Debugging](#performance--debugging)
- [Security](#security)
- [Learning & Resources](#learning--resources)

## Languages & Core Tools

Core technologies and tools for building iOS applications.

- [Swift](https://swift.org/) — Primary programming language for iOS development.
- [Xcode](https://developer.apple.com/xcode/) — Official IDE for building iOS applications.
- [Swift Package Manager](https://www.swift.org/package-manager/) — Dependency management tool integrated with Swift.
- [SwiftLint](https://github.com/realm/SwiftLint) — Tool to enforce Swift style and conventions.
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) — Code formatter for Swift.

## UI Frameworks

Libraries and tools for building user interfaces.

- [SwiftUI](https://developer.apple.com/xcode/swiftui/) — Declarative UI framework for building iOS apps.
- [UIKit](https://developer.apple.com/documentation/uikit) — Traditional UI framework for iOS applications.
- [Texture (AsyncDisplayKit)](https://github.com/TextureGroup/Texture) — Framework for smooth asynchronous UI rendering.
- [SnapKit](https://github.com/SnapKit/SnapKit) — DSL for Auto Layout constraints.
- [Lottie iOS](https://github.com/airbnb/lottie-ios) — Library for rendering animations in iOS apps.

## Architecture & Patterns

Approaches for structuring scalable and maintainable iOS applications.

- MVC (Model-View-Controller) — Apple’s traditional architecture pattern.
- MVVM (Model-View-ViewModel) — Separation of UI and business logic.
- VIPER — Modular architecture for large-scale applications.
- Clean Architecture — Layered architecture for maintainability and testability.
- The Composable Architecture (TCA) — Predictable state management system for Swift applications.


## Networking

Libraries and tools for handling API communication.

- [URLSession](https://developer.apple.com/documentation/foundation/urlsession) — Native networking API for iOS.
- [Alamofire](https://github.com/Alamofire/Alamofire) — HTTP networking library for Swift.
- [Moya](https://github.com/Moya/Moya) — Network abstraction layer built on top of Alamofire.
- [Apollo iOS](https://github.com/apollographql/apollo-ios) — GraphQL client for iOS.

## Data Persistence

Tools for storing and managing local data.

- [Core Data](https://developer.apple.com/documentation/coredata) — Framework for managing object graphs and persistence.
- [Realm](https://github.com/realm/realm-swift) — Mobile database for iOS.
- [SQLite.swift](https://github.com/stephencelis/SQLite.swift) — Type-safe SQLite wrapper.
- [GRDB.swift](https://github.com/groue/GRDB.swift) — SQLite toolkit for Swift.
- [UserDefaults](https://developer.apple.com/documentation/foundation/userdefaults) — Simple key-value storage system.

## Dependency Management

Tools for managing third-party libraries and packages.

- [Swift Package Manager](https://www.swift.org/package-manager/) — Official dependency manager for Swift.
- [CocoaPods](https://cocoapods.org/) — Dependency manager for Swift and Objective-C projects.
- [Carthage](https://github.com/Carthage/Carthage) — Lightweight dependency manager.

## Testing

Frameworks and tools for ensuring code quality and reliability.

- [XCTest](https://developer.apple.com/documentation/xctest) — Native testing framework for iOS.
- [Quick](https://github.com/Quick/Quick) — Behavior-driven development framework for Swift.
- [Nimble](https://github.com/Quick/Nimble) — Matcher framework for writing expressive tests.
- [KIF](https://github.com/kif-framework/KIF) — UI testing framework for iOS apps.
- [SnapshotTesting](https://github.com/pointfreeco/swift-snapshot-testing) — Snapshot testing for UI components.

## CI/CD & Distribution

Tools and platforms for building, testing, and distributing iOS apps.

- [Fastlane](https://fastlane.tools/) — Automation tool for building and releasing iOS apps.
- [Bitrise](https://www.bitrise.io/) — CI/CD platform for mobile development.
- [GitHub Actions](https://github.com/features/actions) — Automation platform for CI/CD workflows.
- [App Store Connect](https://appstoreconnect.apple.com/) — Platform for managing and distributing apps.
- [Firebase App Distribution](https://firebase.google.com/products/app-distribution) — Beta app distribution platform.

## Performance & Debugging

Tools for profiling and optimizing app performance.

- [Instruments](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/) — Performance analysis and profiling tool.
- [Xcode Debugger](https://developer.apple.com/documentation/xcode/debugging) — Built-in debugging tools in Xcode.
- [Reveal](https://revealapp.com/) — UI inspection and debugging tool.
- [Flex](https://github.com/FLEXTool/FLEX) — In-app debugging and exploration tool.

## Security

Tools and practices for securing iOS applications.

- [Keychain Services](https://developer.apple.com/documentation/security/keychain_services) — Secure storage for sensitive data.
- [OWASP Mobile Security](https://owasp.org/www-project-mobile-security/) — Security standards and best practices.
- [TrustKit](https://github.com/datatheorem/TrustKit) — SSL pinning library for iOS.
- [CryptoKit](https://developer.apple.com/documentation/cryptokit) — Framework for cryptographic operations.

## Learning & Resources

Educational resources and references for iOS developers.

- [Apple Developer Documentation](https://developer.apple.com/documentation/) — Official documentation for iOS development.
- [Swift by Sundell](https://www.swiftbysundell.com/) — Articles and tutorials on Swift and iOS development.
- [Hacking with Swift](https://www.hackingwithswift.com/) — Tutorials and projects for learning Swift.
- [Ray Wenderlich (Kodeco)](https://www.kodeco.com/) — Comprehensive learning platform for iOS development.
- [iOS Dev Weekly](https://iosdevweekly.com/) — Weekly newsletter for iOS developers.
- [visionOS.fan](https://visionos.fan/) — Weekly newsletter covering visionOS and Apple Vision Pro updates, apps, and open-source tools.

## Related Awesome Lists

- [Awesome Swift](https://github.com/brandonhimpfen/awesome-swift) — Resources and tools for Swift programming.
- [Awesome Mobile Development](https://github.com/brandonhimpfen/awesome-mobile-development) — Tools and frameworks for mobile apps.
- [Awesome UI Components](https://github.com/brandonhimpfen/awesome-ui-components) — UI libraries and frameworks.
- [Awesome DevOps](https://github.com/brandonhimpfen/awesome-devops) — DevOps tools and practices.
  
## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-sa.svg)](http://creativecommons.org/licenses/by-sa/4.0/)
