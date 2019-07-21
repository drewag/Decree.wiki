Every endpoint type has two ways to make a request: asynchronously and synchronously, but they look different depending on the type.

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

Now, the asynchronous request returns the Output type.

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

So the synchronous method takes the input and returns the output.

```swift
let token = try Login().makeSynchronousRequest(with: .init(username: "username", password: "secret")).token
```