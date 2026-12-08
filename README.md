# iOS CI/CD Starter

A minimal SwiftUI app set up with fastlane and CocoaPods, as a starting point for building an iOS delivery pipeline.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-13.2%2B-000000) ![fastlane](https://img.shields.io/badge/fastlane-ready-00F200)

## What is included

- SwiftUI app with Core Data, unit test and UI test targets
- `Gemfile` that pins fastlane
- `Podfile` with all targets configured
- `fastlane/` folder with an empty `custom_lane` to build on

## Getting started

You need macOS, Xcode, Ruby with Bundler, and CocoaPods.

```bash
git clone https://github.com/m7amdelbana/ci-cd.git
cd ci-cd
bundle install
pod install
open ci-cd.xcworkspace
```

Run the sample lane:

```bash
bundle exec fastlane custom_lane
```

## Add your first lane

Edit `fastlane/Fastfile`. This lane runs the tests:

```ruby
lane :test do
  run_tests(workspace: "ci-cd.xcworkspace", scheme: "ci-cd")
end
```

## Keep secrets out of the repository

Never commit signing certificates, provisioning profiles, App Store Connect keys or passwords. Pass them to fastlane as environment variables from your CI provider's secret store. The `.gitignore` already excludes the common file types.

> Written in 2020 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
