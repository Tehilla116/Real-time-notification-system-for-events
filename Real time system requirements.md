# Real-Time Notification System for a Community Event App

## 1. Overview

This project models a real-time notification system for a community event app that supports 50-100 concurrent users. The system enables users to browse, register for, and receive live updates about community events. It applies key software design patterns (Observer, Singleton, Factory, and Event-Driven) and handles concurrency using optimistic locking and queues.

**System goals**
- Support multiple concurrent registrations without conflicts.
- Provide instant updates to all users when events change (for example, a spot is taken or an event becomes full).
- Include an AI suggester that recommends similar events based on user interests.
- Log user and system activities for admin review.
- Maintain simplicity and scalability within classroom-level complexity.

## 2. System Components

### 2.1 Core Components

- **Event Manager (Singleton)**
	- Central control unit for listing and managing events.
	- Ensures one shared source of truth across all users.
	- Handles concurrency and triggers notifications when changes occur.
- **User Registry**
	- Stores user data and registration history.
	- Handles user subscriptions to events and notification preferences.
- **Notification Service (Observer + Factory)**
	- Observes the Event Manager for changes and pushes updates instantly to all subscribed users.
	- Uses a simple factory pattern to generate different notification types (push, email, in-app).
	- Uses WebSocket (Socket.IO) for real-time communication.
- **AI Suggester**
	- Provides personalized event recommendations using tag-based or simple collaborative filtering.
	- Example: a user who signs up for yoga gets suggestions for similar fitness events.
- **Activity Logger**
	- Captures all user and system actions.
	- Supports admin audits and troubleshooting.

## 3. Concurrency Management

Concurrency is handled using optimistic locking and message queues for high integrity and fairness.

### 3.1 Optimistic Locking Pattern

- Uses a version field on event records.
- When two users attempt to book the same spot:
	- The system compares the stored version with the user version.
	- If mismatched, the later user receives an instant rollback and a notification such as "Sorry, the event is full!".
	- The AI suggester proposes alternatives immediately.

### 3.2 Message Queue (Optional Enhancement)

- A FIFO queue (for example, Redis or RabbitMQ) can serialize registration requests.
- Each registration request is processed sequentially to prevent race conditions.

## 4. Real-Time Architecture

### 4.1 Event-Driven Design

- **Event Publisher:** The Event Manager publishes events such as `EventFull`, `SpotConfirmed`, or `NewEventAvailable`.
- **Subscribers:** Users, the Notification Service, and the AI Suggester subscribe to relevant topics.
- **Real-Time Communication:** Implemented using Socket.IO (Node.js) or Firebase Realtime Database for push-based updates.

This approach avoids polling and keeps latency minimal for connected users.

## 5. AI Recommendations

- The AI suggester uses a content-based filtering approach:
	- Each event has tags (for example, `yoga`, `fitness`, `outdoors`).
	- The system matches user interests with events that share similar tags.
- Optionally implement a basic ML-based recommender using scikit-learn k-NN or TensorFlow Lite.

## 6. Ethical and Practical Considerations

- **Privacy:** Collect only essential user data and protect it with encryption.
- **Fairness:** Ensure first-come-first-served logic for event registration.
- **Accessibility:** Support users on low-end devices or slow networks.
- **Transparency:** Inform users how AI recommendations are generated.

## 7. Technology Stack

| Function              | Recommended Tools                                   |
| --------------------- | ---------------------------------------------------- |
| Frontend              | React, HTML, JavaScript                              |
| Backend               | Node.js (Express) or PHP                             |
| Real-time communication | Socket.IO or Firebase Realtime Database             |
| Database              | MySQL or PostgreSQL with version fields              |
| Queue (optional)      | Redis or RabbitMQ                                    |
| AI module             | Tag-based logic or Python API (scikit-learn)         |

## 8. Design Patterns Summary

| Pattern    | Purpose                        | Implementation                                                             |
| ---------- | ------------------------------ | -------------------------------------------------------------------------- |
| Observer   | Real-time updates              | Event Manager notifies all subscribed users instantly                      |
| Singleton  | Shared access to event list    | One instance of Event Manager for the whole app                            |
| Factory    | Create varied notification types | NotificationFactory generates in-app, push, or email alerts                |
| Event-driven | Scalability and modularity     | Event Publisher emits changes; subscribers react asynchronously             |

## 8. Static Diaggram
<img width="1536" height="1024" alt="Image" src="https://github.com/user-attachments/assets/19a34f46-3189-4348-a2ce-78811a8a3991" />
## 9. Dinamic Diagram
<img width="1536" height="1024" alt="Image" src="https://github.com/user-attachments/assets/bcf2c51e-9638-44a0-ae6a-e5f6b60d4fc9" />

