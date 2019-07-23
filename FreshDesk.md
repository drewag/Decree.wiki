Communicate with the API for [FreshDesk](https://freshdesk.com).

Configuration
==============

You will have to configure a couple properties on the service before you use it.

- Domain: Your account's domain (`<domain>.freshdesk.com`)
- API Key

The easiest way to do this is to update the shared instance:

```swift
FreshDesk.shared.configure(domain: "domain", apiKey: "KEY")
```

This will make the requests be posted to `domain.freshdesk.com`.

Endpoints
==========

Create Ticket
-----------

There are several properties to define for a ticket.

```swift
let ticket = FreshDesk.Ticket(
    // The kind of ticket
    kind: .bug,

    // Where the ticket is being generated from
    source: .mobihelp,

    // The status
    status: .open,

    // The ticket's importance
    priority: .medium,

    // The name of the user the ticket is for
    name: "User Name",

    // The email of the user the ticket is for
    email: "user@example.com",

    // The subject of the ticket
    subject: "Subject",

    // The body of the ticket
    description: "Description",

    // Attachments to include on the ticket (optional)
    attachments: [
        File(name: "file1.txt", text: "one"),
        File(name: "file2.txt", text: "two"),
    ]
)
```

Then you can send perform this request with the ticket.

```swift
FreshDesk.CreateTicket().makeRequest(with: ticket) { _ in }
```