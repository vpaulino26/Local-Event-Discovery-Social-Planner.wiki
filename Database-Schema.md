# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the Database Schema page

**Purpose:** Describe the structure of the Firestore database used in Eventure, including how data is organized, how collections relate to one another, and how the database supports app functionality.

---

## 📊 Database Diagram

The Firestore database is organized around user profiles, events, and social interaction features.

- Users can create and interact with events
- Users can connect with other users (friends and requests)
- Users can talk with their friends
- A shared username registry is used to prevent duplicate usernames

---

## 📁 Collections and Documents
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/667cddd3-0e2f-473f-b8f3-ff7400895cd4" />


### `users`

**Purpose:** Stores user profile information, preferences, and social connections.

Each document represents a single authenticated user.

**Stored data includes:**
- Account and profile information (email, display name, profile photo)
- Location and discovery preferences
- Selected interests
- Social relationships with other users (friends and friend requests)

This collection is critical to most app features and is referenced by other collections.

---

### `CustomEvents`

**Purpose:** Stores events created directly inside the app by users.

Each document represents one custom event.

**Stored data includes:**
- Event name and description
- Date, start time, and end time
- Location information
- Optional event image stored in Firebase Storage

These events are separate from third-party events (such as Ticketmaster events).

---

### `chats`

**Purpose:** Stores metadata for group chats and conversations.

Each document represents a single chat room.

**Typical usage includes:**
- Tracking chat participants
- Storing creation timestamps
- Maintaining references to recent activity

---

### `chat_messages`

**Purpose:** Stores individual messages sent within chats.

Each document represents a single message.

**Typical usage includes:**
- Linking a message to a specific chat
- Identifying the sending user
- Storing message content and timestamps

---

### `usernames`

**Purpose:** Maintains a registry of usernames already in use.

This collection is used to:
- Enforce username uniqueness during signup, profile updates, and adding friends
- Prevent multiple users from selecting the same username

---

## 🔗 Relationships Between Collections

- User documents reference other users to represent friends and friend requests
- Chat documents reference users as participants
- Message documents reference both the chat they belong to and the user who sent them
- Images referenced in Firestore documents are stored in Firebase Storage

---

## 🧠 Design Notes

- Firestore document references are used instead of duplicating user data
- Firebase Authentication `uid` is used as the primary identifier across collections
- Media files are stored separately in Firebase Storage for scalability
- The schema is designed to support real-time updates and social interactions

---

## 🧾 JSON Schema
{
  "collection": "users", 
  "document": { 
    "uid": "string", 
    "email": "string", 
    "display_name": "string", 
    "name": "string", 
    "photo_url": "string", 
    "created_time": "datetime", 
    "phone_number": "string", 
    "date_of_birth": "datetime", 
    "city": "string", 
    "state": "string", 
    "interests": ["string"], 
    "event_radius": "number", 
    "eventDate": "datetime", 
    "friends": ["ref:users"], 
    "outgoingRequests": ["ref:users"], 
    "incomingRequests": ["ref:users"] 
  }
}
