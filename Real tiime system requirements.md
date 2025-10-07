# Real-time System Requirements

## 1. Key Components
- **Event Manager:** Handles listing events, checking spots left, and updating when full.
- **User Registry:** Manages user profiles, sign-ups, and subscriptions.
- **Notification Sender:** Sends real-time alerts to users.
- **AI Suggester:** Analyzes user likes (e.g., past sign-ups) to recommend similar events.

### Additional Components
- **Log Manager:** For admins to review sign-ups.
- **Concurrency Checker:** To prevent double bookings.

## 2. Design Patterns for Notification

The assignment calls out notifications, user actions, and shared resources like event spots. My searches confirm three patterns that nail this without overcomplicating our simple model.

### Observer Pattern
Lets one "subject" (like our EventManager) push updates to many "observers" (users or services) instantly when states change.

- **Why it fits:** Perfect for real-time updates. Users "subscribe" to an event; when the spots are full, the event manager sends a notification instantly. No polling (constantly checking), just push updates.
- **Pros:** Efficient for one-to-many communication and scales well for 50-100 users.
- **Cons:** If there are too many observers, it could overload the subject.
- **Singleton Use:** Use Singleton for a single shared Event Manager everyone observes—avoids multiple conflicting lists.

### Factory Pattern

- **Simple Explanation:** A "factory" class creates different types of objects without you specifying exact details upfront. Like a notification factory that spits out "email," "push," or "in-app" alerts based on user preferences.
- **Why It Fits Here:** For varied notifications (e.g., "full", "confirmed", AI suggestion). The AI Suggester could use a factory to generate personalized event recommendations without hardcoding everything.
- **Pros:** Flexible—easy to add new notification types later (e.g., SMS). Keeps code organized.
- **Cons:** Slightly more setup initially.

## Static Image
<image src="WhatsApp Image 2025-10-07 at 07.52.14.jpeg">

## 3. Concurrency

### What is concurrency?
This is when multiple things (e.g., users registering) happen at the same time.

### Problems Without Concurrency Patterns
1.  **Race Condition:** Two or more users read the same data (e.g., "5 spots left"), both "book" it, and the system overwrites—boom, overbooking.
2.  **Double Booking:** The system allows multiple claims on limited resources without checks, like two people snagging the last ticket.
3.  **Lost Updates:** One user's change (e.g., registration) gets silently overwritten by another's, like edits clashing in a shared doc.
4.  **Inconsistent State:** Parts of the system see different "truths" (e.g., Event Manager says full, but User Registry allows more).

### Patterns That Handle Concurrency

#### 1. Optimistic Concurrency Control (OCC) Pattern
- **Easy Analogy:** Like two friends grabbing the last cookie from a jar. You both eye it (read the data), but instead of fighting upfront, you each take a bite in your mind and check at the end: "Did it taste the same as when I grabbed it?" If yes, yum—yours. If not (someone else munched), oh well, try again or grab a backup.
- **How It Works (Step-by-Step Detail):**
    1.  **Read Freely:** Your app lets users read data (e.g., spots left) without locking anything—super fast, no waiting. It "remembers" the data's version (like a timestamp or number) at that moment.
    2.  **Work Offline:** The user fills out the form (processes locally). No one else is blocked—they can read too.
    3.  **Check & Commit:** When saving, the app compares: "Does the current version match what I remembered?" If yes, the update succeeds (e.g., spots -= 1). If no (someone else changed it), rollback—notify the user and retry or suggest alternatives.
    4.  **Repeat if Needed:** Retries happen rarely in low-conflict spots, keeping things zippy. This assumes "conflicts are rare," hence "optimistic."
- **Our App Example:** User A sees 1 yoga spot (version=5) and starts registering. User B sneaks in and grabs it (updates to version=6). User A tries to save: "Version mismatch!" The app rolls back, sends "Sorry, full—AI suggests pilates?" and notifies User B "Confirmed!" No double-booking, and real-time alerts via Observer. This ties to our Notification Sender for instant "what-if" fixes.

#### 2. Pessimistic Locking Pattern
- **Easy Analogy:** Back to the cookie jar, but pessimistic: The first friend slaps a "Mine!" sticker on it right away, so the second waits patiently (or leaves). No sharing drama, but the jar's off-limits till the sticker's peeled.
- **How It Works (Step-by-Step Detail):**
    1.  **Lock on Read:** As soon as a user peeks (reads data), the app grabs an exclusive lock—like a database saying "Hold up, this event's frozen for you." Others trying to read/write that spot wait in line.
    2.  **Do Your Thing:** The locked user works safely (registers, updates spots). No one else can touch it—prevents conflicts upfront.
    3.  **Unlock on Finish:** Once saved (or canceled), release the lock. Waiting users jump in one-by-one.
    4.  **Handle Waits:** If too many wait, set timeouts (e.g., 10s) to avoid eternal hangs—the app notifies "Try later?" Locks can be row-level (just one event) for finer control.
- **Our App Example:** User A reads the last spot—bam, locks the event row. User B tries: "Locked, wait!" User A books it and unlocks. User B gets in next, sees 0 spots, and gets a "Full!" alert. Our Queue could hold waiters, and the Log Manager tracks who waited for admin fairness. Perfect for high-stakes scenarios like the "last spot"—no confusion in notifications.

#### 3. Message Queue Pattern
- **Easy Analogy:** Like a coffee shop line: Customers (users) drop orders in a queue slip-box (no cutting). Baristas (workers) grab slips one-by-one, make drinks, and call "Ready!" No chaos—everyone gets served in order, even if the shop's slammed.
- **How It Works (Step-by-Step Detail):**
    1.  **Drop in Queue:** Incoming requests (e.g., registrations) go into a FIFO (first-in-first-out) queue—like RabbitMQ or SQS. Producers (app frontend) add without waiting.
    2.  **Buffer & Order:** The queue holds everything safely—multiple adds happen concurrently, but processing is sequential (one worker at a time).
    3.  **Process Atomically:** Workers dequeue, check/do work (e.g., atomic spot update), then ack (confirm done). If it fails, requeue or dead-letter (park for review).
    4.  **Notify & Scale:** On success, publish events for real-time alerts (e.g., via Pub/Sub). Add more workers for speed—scales horizontally.

#### 4. Event Sourcing Pattern
- **Easy Analogy:** Like a video game save: Instead of just "Level 5, 3 lives," it records every move ("Jumped at 2:15, Died at 3:02, Respawned"). Replay the tape to rebuild your spot anytime—undo deaths or audit "Did I cheat?"
- **How It Works (Step-by-Step Detail):**
    1.  **Capture as Events:** Every change is an immutable event (e.g., "SpotClaimedByUserX"). Append to a log (event store like Kafka)—no overwrites, just add.
    2.  **Store Sequentially:** Events pile up in order—full history, timestamped for audits.
    3.  **Replay for State:** To get the current view (e.g., spots left), replay events from the start: Apply "Claim1" (-1 spot), "Claim2" (-1), etc. Projections (views) cache this for speed.
    4.  **Handle Queries/Undos:** For reads, build on-the-fly or from a cache. To undo, skip bad events. Great for temp apps needing history.

## 4. Event-Driven Design
Instead of constant "polling" (app checking "Any changes?" every second—wasteful and slow), components "publish" events (e.g., "SpotTaken") to a central hub. Others "subscribe" and react instantly.
- **Analogy:** A group chat—someone posts a message (event), and everyone subscribed gets it pushed live, no manual refresh needed.
## Summary & Trade-offs

### Trade-offs

- **Simple vs. Scalable:** Easy designs are quick to build but may struggle with many users; complex designs scale better but require more resources.
- **Speed vs. Accuracy:** Instant updates improve user experience but can introduce minor errors; stricter checks ensure accuracy but may slow down the system.
- **Basic AI vs. Advanced AI:** Tag-based suggestions are lightweight and fast; advanced AI offers smarter recommendations but increases complexity and raises privacy concerns.

### Ethical Considerations

- **Privacy:** Collect only necessary data, store it securely, and avoid sharing with third parties.
- **Fairness:** Ensure first-come-first-served access and implement measures to prevent bots.
- **Inclusion:** Design for accessibility, supporting users with limited devices or internet connectivity.
- **Transparency:** Clearly explain how user data is used and how AI-driven suggestions are generated.

### How AI/Research Helped

AI tools recommended the Observer pattern for real-time notifications, enabling instant updates (e.g., "Event Full", "Spot Confirmed") to multiple users. Research supported combining Observer with Factory (for flexible notification creation) and Singleton (for a unified event manager), helping to address issues like race conditions, double bookings, and inconsistent system states..





