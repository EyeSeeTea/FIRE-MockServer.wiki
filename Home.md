# Models

## NewUserRequest

- id: String
- user: User
- created: Date
- adminUser: User
- state: String ("pending" | "finished")

## User
- id: String
- name: String
- username: String
- address: String
- avatarUrl: String
- email: String
- gender: String ("male" | "female")
- state: String ("pending" | "active")
- phoneNumber: String
- created: Date
- lastAccess: Date

## Notifications

- type: String
  - "newUserRequest":
    - newUserRequest: NewUserRequest
  - "newUserAccepted": 
    - newUserRequest: NewUserRequest
  - "messageSent":
    - message: Message
  - "profileUpdated":
    - user: User
  - "toppedUp":
    - voucher: Voucher

## Message

- text: String
- from: User
- to: User
- sent: Date

## Pricing

- local:
  - mobile: Number
  - landLines: Number
- national:
  - mobile: Number
  - landLines: Number
- international (List): 
  - country: String
  - mobile: Number
  - landLines: Number

## Voucher

- user: User
- state: String ("active" | "pending" | "depleted")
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

## CallPricing

- gsm: Number
- voip: Number

# Actions

## Pre-login

- POST /newUserRequests (NewUserRequest) -> OK/FAIL

## Admin

### Notifications

- GET /notifications -> [Notification]

- POST /newUserRequests/{id} -> OK/FAIL
- DELETE /newUserRequests/{id} -> OK/FAIL

### Users

- GET /users -> [User]

- GET /users/id -> User
- PUT /users/id User -> OK/FAIL

- DELETE /users/{id} -> OK/FAIL

- GET /users/{id}/messages -> [Message]
- POST /users/{id}/messages (Message) -> OK/FAIL

### Billing
- GET /pricing -> Pricing
- PUT /pricing (Pricing) -> OK/FAIL

## WifiCall
### Call
- GET /callPricing -> CallPricing

### Contacts
- ? GET /contacts -> [User]

### History
- ? GET /history -> History

### Top Up
- GET /vouchers -> [Voucher]
- POST /vouchers (Voucher) -> OK/FAIL

## Settings
- PUT /user/{id} (User[partial]) -> OK/FAIL