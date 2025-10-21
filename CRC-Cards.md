# OO Analysis
## Event Lottery System - CRC Cards

## Class-Responsibility-Collaborator Analysis
This document contains the initial object-oriented analysis for the Event Lottery System.

Each card shows a class's responsibilities (what it knows and does) and collaborators (which other classes it works with), we could modify how we represent these later but this seemed straightforward way to get my thoughts together.

## ACTOR CLASSES
These represent the different types of users in the system.

## User (Abstract Base Class)
 CLASS: User (Abstract)  
| RESPONSIBILITIES | COLLABORATORS | 
| --------------- | --------------- | 
| • Store device ID | • Profile | 
| • Store user role | • DeviceAuthenticator | 
| • Authenticate user | | 
| • Manage profile reference |  | 
| • Provide role identification |  | 
**Related User Stories:** US 01.07.01

**Notes:** Abstract base class. Entrant, Organizer, and Administrator all extend from User

# System Roles and Entities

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




