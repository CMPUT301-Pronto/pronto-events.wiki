# OO Analysis
## Event Lottery System - CRC Cards

## Class-Responsibility-Collaborator Analysis
This document contains the initial object-oriented analysis for the Event Lottery System.

Each card shows a class's responsibilities (what it knows and does) and collaborators (which other classes it works with), we could modify how we represent these later but this seemed straightforward way to get my thoughts together.

## ACTOR CLASSES
These represent the different types of users in the system.

## User (Abstract Base Class)

| **CLASS:** User (Abstract) |  |
|-----------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Store device ID          | • Profile |
| • Store user role          | • DeviceAuthenticator |
| • Authenticate user        |  |
| • Manage profile reference |  |
| • Provide role identification |  | 
**Related User Stories:** US 01.07.01

**Notes:** Abstract base class. Entrant, Organizer, and Administrator all extend from User

## Entrant

| **CLASS:** Entrant |  |
|---------------------|--|
| **Responsibilities** | **Collaborators** |
| • Join event waiting lists  | • Event |
| • Leave waiting lists       | • WaitingList |
| • Accept lottery invitations | • Notification |
| • Decline invitations       | • QRCodeScanner |
| • View event history        | • Profile |
| • Scan QR codes for events  | • Lottery |
| • Filter events by interests |  |
| • View waiting list status  |  |

**Related User Stories:**  
`US 01.01.01, US 01.01.02, US 01.01.03, US 01.01.04, US 01.02.03, US 01.05.01, US 01.05.02, US 01.05.03, US 01.05.04, US 01.05.05, US 01.06.01, US 01.06.02`

**Notes:**  
Primary user type. Interacts with waiting lists and receives lottery notifications.

---

## Organizer

| **CLASS:** Organizer |  |
|-----------------------|--|
| **Responsibilities** | **Collaborators** |
| • Create events               | • Event |
| • Set registration periods    | • WaitingList |
| • Generate QR codes           | • Lottery |
| • View waiting list entrants  | • QRCodeGenerator |
| • Execute lottery draws       | • Notification |
| • Send notifications          | • EventPoster |
| • Upload/update event posters | • Geolocation |
| • Manage entrant selections   |  |
| • Cancel entrants             |  |
| • Export entrant lists        |  |
| • Set waiting list capacity   |  |
| • Enable/disable geolocation  |  |

**Related User Stories:**  
`US 02.01.01, US 02.01.04, US 02.02.01, US 02.02.02, US 02.02.03, US 02.03.01, US 02.04.01, US 02.04.02, US 02.05.01, US 02.05.02, US 02.05.03, US 02.06.01–05, US 02.07.01–03`

**Notes:**  
Most complex actor. Manages entire event lifecycle from creation through lottery execution.

---

## Administrator

| **CLASS:** Administrator |  |
|---------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Browse all events     | • Event |
| • Browse all profiles   | • Profile |
| • Browse all images     | • EventPoster |
| • Remove events         | • NotificationLog |
| • Remove profiles       | • Organizer |
| • Remove images         |  |
| • Remove organizers     |  |
| • Review notification logs |  |

**Related User Stories:**  
`US 03.01.01, US 03.02.01, US 03.03.01, US 03.04.01, US 03.05.01, US 03.06.01, US 03.07.01, US 03.08.01`

**Notes:**  
System administrator with elevated privileges for moderation and content management.

---

# Entity Classes

These represent the core data objects stored in the system.

---

## Event

| **CLASS:** Event |  |
|------------------|--|
| **Responsibilities** | **Collaborators** |
| • Store event ID              | • Organizer |
| • Store name and description  | • WaitingList |
| • Store event dates           | • EventPoster |
| • Store location              | • QRCode |
| • Store registration period   | • Lottery |
| • Store capacity limit        |  |
| • Track geolocation setting   |  |
| • Maintain event status       |  |
| • Validate registration times |  |
| • Check capacity availability |  |

**Related User Stories:**  
`US 02.01.01, US 02.01.04, US 01.01.03, US 01.05.04, US 01.05.05`

**Notes:**  
Central entity. Contains all event details and connects to waiting list and lottery.

## EventPoster

| **CLASS:** EventPoster |  |
|-------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Store image ID              | • Event |
| • Store image URL             | • Organizer |
| • Store upload metadata       | • FirebaseStorage |
| • Handle image upload         | • Administrator |
| • Handle image replacement    |  |
| • Provide image reference     |  |
| • Delete image from storage   |  |

**Related User Stories:**  
`US 02.04.01, US 02.04.02, US 03.03.01, US 03.06.01`

**Notes:**  
Manages promotional posters. Links to Firebase Storage for actual image files.

---

## QRCode

| **CLASS:** QRCode |  |
|-------------------|--|
| **Responsibilities** | **Collaborators** |
| • Store QR code ID            | • Event |
| • Store encoded data          | • QRCodeGenerator |
| • Link to associated event    | • QRCodeScanner |
| • Provide event ID            |  |
| • Store QR image reference    |  |

**Related User Stories:**  
`US 02.01.01, US 01.06.01`

**Notes:**  
Generated uniquely for each event. Contains encoded event ID for scanning.

---

## NotificationLog

| **CLASS:** NotificationLog |  |
|-----------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Record notification events  | • Notification |
| • Store timestamp             | • Administrator |
| • Store sender ID             | • FirebaseManager |
| • Store recipient list        |  |
| • Store message content       |  |
| • Store notification type     |  |
| • Provide log query interface |  |
| • Support log filtering       |  |

**Related User Stories:**  
`US 03.08.01`

**Notes:**  
Audit trail for all notifications sent. Allows administrators to review organizer communications.

---

# Service Classes

These classes perform operations and business logic.

---

## Lottery

| **CLASS:** Lottery |  |
|---------------------|--|
| **Responsibilities** | **Collaborators** |
| • Execute random selection    | • WaitingList |
| • Select N winners from list  | • Entrant |
| • Track selected entrants     | • Notification |
| • Track declined invitations  | • Event |
| • Execute replacement draws   |  |
| • Maintain selection history  |  |
| • Ensure no duplicates        |  |
| • Record lottery results      |  |

**Related User Stories:**  
`US 02.05.02, US 02.05.03, US 01.05.01`

**Notes:**  
Core business logic. Implements fair random selection algorithm. High-risk component.

---

## Notification

| **CLASS:** Notification |  |
|--------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Send lottery win messages   | • Entrant |
| • Send lottery loss messages  | • Organizer |
| • Send organizer messages     | • NotificationLog |
| • Check user preferences      | • Profile |
| • Batch send to groups        | • FirebaseCloudMessaging |
| • Log all notifications       |  |
| • Handle notification errors  |  |

**Related User Stories:**  
`US 01.04.01, US 01.04.02, US 01.04.03, US 02.05.01, US 02.07.01, US 02.07.02, US 02.07.03`

**Notes:**  
Wraps Firebase Cloud Messaging. Respects user notification preferences.

---

## QRCodeGenerator

| **CLASS:** QRCodeGenerator |  |
|-----------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Generate unique QR codes    | • Event |
| • Encode event information    | • QRCode |
| • Create scannable image      | • Organizer |
| • Validate encoding           |  |

**Related User Stories:**  
`US 02.01.01`

**Notes:**  
Uses QR generation library (e.g., ZXing). Creates codes when organizer publishes event.

---

## QRCodeScanner

| **CLASS:** QRCodeScanner |  |
|---------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Access device camera        | • QRCode |
| • Scan QR codes               | • Event |
| • Decode QR data              | • Entrant |
| • Retrieve event from code    |  |
| • Navigate to event details   |  |
| • Handle scanning errors      |  |

**Related User Stories:**  
`US 01.06.01, US 01.06.02`

**Notes:**  
Uses ZXing or Google ML Kit. High-risk: requires camera permissions and library integration.

---

## DeviceAuthenticator

| **CLASS:** DeviceAuthenticator |  |
|--------------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Get device unique ID        | • User |
| • Authenticate by device      | • Entrant |
| • Create user session         | • Organizer |
| • Maintain auth state         |  |
| • Handle first-time setup     |  |

**Related User Stories:**  
`US 01.07.01`

**Notes:**  
High-risk. Security implications of device-based auth. Consider Android ID vs alternatives.

---

## FirebaseManager

| **CLASS:** FirebaseManager |  |
|-----------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Manage Firebase connections | • Event |
| • Execute CRUD operations     | • Profile |
| • Handle real-time listeners  | • WaitingList |
| • Sync data changes           | • EventPoster |
| • Manage Cloud Storage        | • NotificationLog |
| • Handle query operations     |  |
| • Manage transactions         |  |

**Related User Stories:**  
_All stories requiring data persistence_

**Notes:**  
Foundational class. Abstracts Firebase operations. Consider splitting into repository classes per entity.

---

# Collection Classes

---

## WaitingList

| **CLASS:** WaitingList |  |
|--------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Maintain entrant list       | • Event |
| • Add entrants                | • Entrant |
| • Remove entrants             | • Geolocation |
| • Check if entrant exists     | • Lottery |
| • Provide entrant count       |  |
| • Enforce capacity limits     |  |
| • Store geolocation data      |  |
| • Provide list for lottery    |  |

**Related User Stories:**  
`US 01.01.01, US 01.01.02, US 02.02.01, US 02.02.02, US 02.03.01, US 01.05.04`

**Notes:**  
Manages the pool of interested entrants. Optionally stores where each entrant joined from.

---

## ResponsePendingList

| **CLASS:** ResponsePendingList |  |
|--------------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Maintain accepted list                  | • Event |
| • Add user from waiting list if they win  | • Entrant |
| • Remove if decline or accept offer       | • Geolocation |
| • Check if entrant exists                 | • Lottery |
| • Provide pending count                   |  |
| • Enforce capacity limits                 |  |
| • Store geolocation data                  |  |

---

## InEventList

| **CLASS:** InEventList |  |
|--------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Maintain InEvent list                      | • Event |
| • Add user from pending list if they accept  | • Entrant |
| • Remove if they cancel their event spot     | • Geolocation |
| • Check if entrant exists                    | • Lottery |
| • Provide participant count                  |  |
| • Enforce capacity limits                    |  |
| • Store geolocation data                     |  |

---

# Value Objects

---

## Geolocation

| **CLASS:** Geolocation |  |
|-------------------------|--|
| **Responsibilities** | **Collaborators** |
| • Store latitude              | • WaitingList |
| • Store longitude             | • Entrant |
| • Validate coordinates        | • Event |
| • Calculate distances         |  |
| • Provide map visualization data |  |

**Related User Stories:**  
`US 02.02.02, US 02.02.03`

**Notes:**  
Optional feature. Captures device location when joining waiting list. Used for map visualization.

---

# Class Summary

### By Category

- **Actor Classes:** 4 (User, Entrant, Organizer, Administrator)  
- **Entity Classes:** 5 (Event, Profile, EventPoster, QRCode, NotificationLog)  
- **Service Classes:** 6 (Lottery, Notification, QRCodeGenerator, QRCodeScanner, DeviceAuthenticator, FirebaseManager)  
- **Collection Classes:** 1 (WaitingList)  
- **Value Objects:** 1 (Geolocation)

**Total: 17 Classes**

---

## High-Priority Classes for Halfway Checkpoint

1. **User / Entrant / Organizer** – Core actors  
2. **Event** – Central entity  
3. **Profile** – User data  
4. **WaitingList** – Core collection  
5. **DeviceAuthenticator** – Required for all user operations  
6. **FirebaseManager** – Data persistence foundation  
7. **QRCodeGenerator** – Event creation requirement  
8. **Lottery** – Core business logic  

---

## High-Risk Classes Requiring Research

- **DeviceAuthenticator** – Security implications  
- **QRCodeScanner** – Library selection and camera permissions  
- **Lottery** – Algorithm correctness and fairness  
- **Geolocation** – Google Maps API integration  
- **FirebaseManager** – Should this be split into multiple repository classes?  

---

# Design Questions for Team Discussion

### 1. Authentication Approach

**Question:** Should we use Android device ID (`Settings.Secure.ANDROID_ID`) or implement a more secure authentication system?  

- **Pros:** Simple, no password management  
- **Cons:** Security concerns, can't switch devices easily  
- **User Story Impact:** `US 01.07.01`

---

### 2. Lottery Class Design

**Question:** Should `Lottery` be a standalone service class, or should lottery logic be methods within the `Event` class?  

- **Current Design:** Separate class  
- **Alternative:** `Event.executeLottery()` method  
- **Consideration:** Single Responsibility Principle vs simplicity  

---

### 3. Firebase Architecture

**Question:** Should `FirebaseManager` be one class handling all Firebase operations, or split into:  

- `EventRepository`  
- `ProfileRepository`  
- `WaitingListRepository`  
- `NotificationRepository`  

- **Current Design:** Single manager  
- **Alternative:** Repository pattern per entity  
- **Trade-off:** Simplicity vs separation of concerns  

---

### 4. QR Code Classes

**Question:** Do we need separate `QRCodeGenerator` and `QRCodeScanner` classes, or one `QRCodeService`?  

- **Current Design:** Separate classes  
- **Rationale:** Different responsibilities (generation vs scanning)  
- **Alternative:** Single service with static methods  

---

### 5. Notification Integration

**Question:** Should the `Notification` class directly wrap Firebase Cloud Messaging, or should we abstract it further?  

- **Current Design:** `Notification` class uses FCM  
- **Alternative:** `NotificationProvider` interface with FCM implementation  
- **Consideration:** Future extensibility to other notification services  

---



