# Models

## NewUserRequest

- id: Int
- user: User
- created: Date
- updated: Date
- adminUser: User
- state: String ("pending" | "accepted" | "rejected")

## User

- id: Int
- name: String
- username: String
- address: String
- avatarUrl: String
- email: String
- gender: String ("male" | "female")
- state: String ("pending" | "active")
- phoneNumber: String
- created: Date
- updated: Date
- lastAccess: Date

## Notifications

- id: Int
- created: Date
- seen: Bool
- type: String
  - "newUserRequest". Extra fields:
    - newUserRequest: NewUserRequest
  - "newUserAccepted". Extra fields:
    - newUserRequest: NewUserRequest
  - "messageSent". Extra fields:
    - message: Message
  - "profileUpdated". Extra fields:
    - user: User
  - "toppedUp". Extra fields:
    - voucher: Voucher

## Message

- id: Int
- fromUser: User
- toUser: User
- text: String
- created: Date

## Pricing

- localMobile: Number
- localLandLines: Number
- nationalMobile: Number
- nationalLandLines: Number
- international (List): 
  - country: String
  - mobile: Number
  - landLines: Number

## Voucher

- id: Int
- user: User
- state: String ("inactive" | "active" | "depleted")
- creditRemaining: Number
- creditTotal: Number
- code: String
- url: String
- bulkNumber: String
- Vendor: String
- created: Date
- activated: Date
- assigned: Date
- depleted: Date

## CallPrice

- gsm: Number
- voip: Number

# Actions

## Pre-login

- POST /newUserRequests : NewUserRequest -> OK/FAIL

## Admin

### Notifications

- GET /notifications -> [Notification]

- POST /newUserRequests/{id}/accept -> OK/FAIL
- POST /newUserRequests/{id}/reject -> OK/FAIL

### Users

- GET /users -> [User]
- GET /users/{id} -> User
- PATCH /users/{id} User -> OK/FAIL
- DELETE /users/{id} -> OK/FAIL

- GET /users/{id}/messages -> [Message]
- POST /users/{id}/messages : Message -> OK/FAIL

### Billing

- GET /pricing -> Pricing
- PATCH /pricing : Pricing -> OK/FAIL

## WifiCall

### Call

- GET /callPrice/{number} -> CallPrice

### Contacts

- ? GET /contacts -> [User]

### History

- ? GET /history -> History

### Top Up

- GET /users/{id}/vouchers -> [Voucher]
- POST /users/{id}/vouchers : Voucher -> OK/FAIL

## Settings

- PATCH /users/{id} : User -> OK/FAIL