# Babcock UMIS App - Backend Architecture

## 1. Architectural Layer
* **Layer:** Backend Layer. This stays between the app interface on the students phone and the school's database.
* **Step:** Handling of requests and Data Syncing. When a student opens the app, this step receives their request, checks their login status(logged in or not), pulls cache if present, and sends back small updates without overloading the original UMIS server.

## 2. Backend component
To keep the app from crashing or slowing down when alot of students log in at once, the backend has four parts:

1. **API Gateway:** Acts as the entry point for all app requests. It controls traffic and queues requests during periods where students tend to log in the most like during course registration or when results rlease so the server stays up.
2. **Authentication Service:** Opens with the phone's fingerprint or face ID. Once the phone confirms the owner of the account, this service verifies their login so that they can access their portal quickly without having to type in theirpasswords.
3. **Caching and Background Sync Service:** Saves normall/small data (like timetables and student accounts) in the users device ram/temporary memory and updates data in the background. This makes the app open faster and saves students data on terrible school network.
4. **Announcements:** sbhows official school updates like academic calendar change, holidays, and results release then sends them to students as notifications on their phones.

## 3. Why I Chose These backend technology
* **Node.js (with Express):** UMIS usually crashes or doesnt open at all because too many students connect at the same time. Node.js handles multiple connections efficiently without lag.
* **Redis:** Used for data cacheing so frequently viewed information loads fast instead of going to the main database every single time to get the info.
* **REST API with JSON:** JSON sends small data packets rather than heavy web pages, which keeps the app fast even when network is bad.
* **JWT (JSON Web Tokens):** Lets the backend verify logged in users quickly alongside biometric login.

