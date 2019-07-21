Declaring Web Services
========

You will most likely only have to declare one `WebService` per project unless your project communicates with multiple services.

This is the entire `WebService` protocol:

```swift
public protocol WebService {
    // MARK: Core

    static var shared: Self {get}
    var baseURL: URL {get}

    // MARK: Configuration

    func configure(_ request: inout URLRequest) throws
    func configure(_ encoder: inout JSONEncoder) throws
    func configure(_ decoder: inout JSONDecoder) throws

    // MARK: Validation

    func validate<E: Endpoint>(_ response: URLResponse, for endpoint: E) throws
    func validate<E: Endpoint>(_ response: BasicResponse, for endpoint: E) throws
}
```

Let's break down our options for implementing each piece.

BasicResponse
------------

This is perhaps the most complex part to customize. This is available if all successful responses from the service include the same field(s). For example, maybe every response includes a "status" property.

If this is not the case, you can simply set it to `NoBasicResponse`:

```swift
struct MyService: WebService {
    typealias BasicResponse = NoBasicResponse

    // ...
}
```

If instead, there are universal properties, you can define a type for it:

```swift
struct MyService: WebService {
    struct BasicResponse {
        let status: String
    }

    // ...
}
```

Here, every response is required to have a "status" property to be considered successful.

**Note:** You can also [perform extra validation on these basic responses](#validation)

Shared
----------

This property simply defines an instance that should be used by default for all requests. Each request can specify a different instance, but this one will be used by default. Usually, this will just be a simple initialization of the type.

```swift
struct MyService: WebService {
    let shared = MyService()

    // ...
}
```

Base URL
-----------

This is probably the most critical piece. The final URL for a request will be formed by adding that endpoint's path to this base URL.

```swift
struct MyService: WebService {
    let baseURL = URL(string: "https://example.com/api/v1")!

    // ...
}
```

Notice that the base URL can still include a base path.

Configuration
----------

There are 3 ways you can configure a request as they are being created.

### URLRequest

If want to modify a request before it goes, out you can implement this method:

```swift
struct MyService: WebService {
    func configure(_ request: inout URLRequest) throws {
        request.addValue("SOME VALUE", forHTTPHeaderField: "KEY")
    }

    // ...
}
```

However, if you don't want to configure it at all, just give it an empty implementation,

```swift
struct MyService: WebService {
    func configure(_ request: inout URLRequest) throws {}

    // ...
}
```

### JSONEncoder and JSONDecoder

With these two methods, you can configure the encoders and decoders for the JSON input format. Most notably, you might want to customize the date formats:

```swift
struct MyService: WebService {
    func configure(_ encoder: inout JSONEncoder) throws {
        encoder.dateEncodingStrategy = .secondsSince1970
    }

    func configure(_ decoder: inout JSONDecoder) throws {
        decoder.dateDecodingStrategy = .secondsSince1970
    }

    // ...
}
```

However, just like with the URLRequest configuration, you can also just leave their implementations blank.

Validation
----------