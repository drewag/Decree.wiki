Installation
==============

### iOS

As git submodule

    git submodle add https://github.com/drewag/DeclarativeHTTPRequests.git external/DeclarativeHTTPRequests
    git submodule update --init --recursive

- Drag 'DeclarativeHTTPRequestsiOS.xcodeproj' into your project
- Add `import DeclarativeHTTPRequests` to the top of any file you would like to use this library in

### Linux and macOS

**Using Swift Package Manager**

```swift
import PackageDescription

let package = Package(
    name: "MyPackage",
    dependencies: [
        .package(url: "https://github.com/drewag/DeclarativeHTTPRequests.git", from: "1.0.0"),
    ]
)
```

Usage
=========

There are two parts to using this framework: implementing the protocols and making the requests.

The Protocols
--------------

There are only 5 key protocols to be aware of:

### WebService

This is the root of a given request.

It defines all the basic properties that a request will have. Most notably, it defines the baseURL.

A WebService can also customize a number of things. Most of these things are defined as instance methods and properties so that you can customize them based on the environment (e.g. Dev, Test, and Prod).

In most projects, you will only ever have to define a single WebService unless you are communicating with multiple services.

### Endpoints

When you declare an endpoint, you will choose between 4 different kinds:

- EmptyEndpoint: This endpoint has no input or output and only succeeds or fails based on the default response validation.
- InEndpoint: This endpoint only has input.
- OutEndpoint: This endpoint only has output.
- InOutEndpoint: This endpoint has both input and output.

When you declare an endpoint, it should implement one, and only one, of these protocols.

### Implementing the Protocols

Once you declare a type that implements either the WebService protocol or one of the Endpoints, the compiler should help you out with the rest. You can also take a look the [README](https://github.com/drewag/DeclarativeHTTPRequests) to see some examples.

However, for some extra information, check out the following pages:
- [Declaring WebServices](Declaring-Web-Services)
- [Declaring Endpoints](Declaring-Endpoints)

Making the Request
-----------------

Each Endpoint instance will have `makeRequest` and `makeSynchronousRequest` method, the signatures of which vary slightly depending on the type of endpoint. For more details, see [Making Requests](Making-Requests).

Built-In Services
-----------

- [Amazon AWS S3](Amazon-AWS-S3)