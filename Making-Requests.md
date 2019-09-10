Every endpoint type has two or three ways to make a request: asynchronously, synchronously, and as a download, but they look different depending on the type.

**Asynchronous**

Most of the time, you will want to use the asynchronous methods. In an app environment, this allows your app to remain responsive while the request is being made.

**Synchronous**

These methods should only be used when you're ok with the current thread being blocked until the entirety of the request is complete. They were designed to be used from a background thread, especially in a backend environment.

**Download**

This is useful for large, usually raw data requests like downloading a file. It's advisable to use this if you expect a large amount of data so that all of that data doesn't have to be held in memory. Instead, the data is streamed to the file system. Because of this, download requests are only available on endpoints with output.

EmptyEndpoint
=========

### Asynchronously

```swift
CheckStatus().makeRequest() { result in
    switch result {
    case .success:
        print("Success :)")
    case .failure(let error):
        print("Error :( \(error)")
    }
}
```

The callback will be called no matter what and you can handle the success or failure cases in the switch statement.

### Synchronously

```swift
try CheckStatus().makeSynchronousRequest()
```

This will throw an error if there are any problems making the request.

InEndpoint
============

An endpoint that takes input does so in the makeRequest method.

```swift
CreateObject().makeRequest(with: .init(name: "Jane")) { result in
    switch result {
    case .success:
        print("Success :)")
    case .failure(let error):
        print("Error :( \(error)")
    }
}
```



It is very similar for the synchronous request.

```swift
try CreateObject().makeSynchronousRequest(with: .init(name: "Jane"))
```

OutEndpoint
============

The callback of makeRequest on an OutEndpoint returns a `Result<Output, Error>` so that you can access the output from the result.

```swift
GetDefaultObject().makeRequest() { result in
    switch result {
    case .success(let output):
        print("Name: \(output.name)")
    case .failure(let error):
        print("Error :( \(error)")
    }
}
```

Since these endpoints have output, there is also a download method.

```swift
GetDefaultObject().makeDownloadRequest() { result in
    switch result {
    case .success(let url):
        // Open or move the url. Otherwise, it will be deleted when
        // callback returns.
        print("Name: \(url)")
    case .failure(let error):
        print("Error :( \(error)")
    }
}
```

The asynchronous request returns the Output type.

```swift
try GetDefaultObject().makeSynchronousRequest()
```

InOutEndpoint
=========

The InOutEndpoint is a combination of the InEndpoint and OutEndpoint formats.

```swift
Login().makeRequest(with: .init(username: "username", password: "secret")) { result in
    switch result {
    case .success(let output):
        print("Token: \(output.token)")
    case .failure(let error):
        print("Error :( \(error)")
    }
}
```

Since these endpoints have output, there is also a download method.

```swift
Login().makeDownloadRequest((with: .init(username: "username", password: "secret")) { result in
    switch result {
    case .success(let url):
        // Open or move the url. Otherwise, it will be deleted when
        // callback returns.
        print("Name: \(url)")
    case .failure(let error):
        print("Error :( \(error)")
    }
}
```

So the synchronous method takes the input and returns the output.

```swift
let token = try Login().makeSynchronousRequest(with: .init(username: "username", password: "secret")).token
```