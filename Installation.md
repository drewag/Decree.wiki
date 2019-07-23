iOS, macOS, and tvOS
=========

Cocoa Pods
----------

[CocoaPods](https://cocoapods.org) is a dependency manager for Swift and Objective-C Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```

Navigate to the project directory and create `Podfile` with the following command:

```bash
$ pod install
```

Inside of your `Podfile`, specify the `XMLCoder` pod:

```ruby
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'YourApp' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for Test
  pod 'Decree', '~> 2.1.0'
end
```

Then, run the following command:

```bash
$ pod install
```

Open the the `YourApp.xcworkspace` file that was created. This should be the
file you use everyday to create your app, instead of the `YourApp.xcodeproj`
file.

As git submodule
--------------

1. First, run the following terminal commands

```bash
    git submodule add https://github.com/drewag/Decree.git external/Decree
    cd external/Decree
    swift package update
```

2. Drag 'Decree.xcodeproj' into your project
3. Select your apps project and the “General” tab
4. Scroll down to Embedded Binaries and click the plus button
5. Select “Decree.framework” and repeat for “CryptoSwift.framework” and “XMLCoder.framework”
6. Add `import Decree` to the top of any file you would like to use this library in

Linux and macOS
============

Using Swift Package Manager
----------------

```swift
import PackageDescription

let package = Package(
    name: "MyPackage",
    dependencies: [
        .package(url: "https://github.com/drewag/DeclarativeHTTPRequests.git", from: "1.0.0"),
    ]
)
```
