Q1. Role of Frontend (FE)
User Interface (UI):  
The frontend is what users see and interact with. It includes layouts, buttons, forms, and visuals designed with HTML, CSS, and JavaScript.
User Interaction:  
Handles events like clicks, typing, scrolling, and drag‑and‑drop. It ensures smooth experiences with responsive design and dynamic updates.
Communication with Backend:  
The frontend sends requests (e.g., via REST APIs or GraphQL) to the backend and displays the returned data. Example: submitting a login form sends credentials to the backend for validation.


Q2. Role of Backend (BE)
Server‑Side Processing:  
Executes logic that cannot run on the client, such as calculations, file handling, or generating dynamic content.
Database Handling:  
Stores, retrieves, and updates data in databases (SQL/NoSQL). Example: saving user profiles or fetching product lists.
Security & Authentication:  
Validates user credentials, manages sessions/tokens, and enforces access control to protect sensitive data.

Q3. Business Logic
Definition:  
Business logic is the set of rules and workflows that define how data is processed and decisions are made in an application. It connects raw data with real‑world requirements.
Examples:
E‑commerce checkout: Applying discounts, calculating shipping, and validating payment.
Banking app: Checking account balance before allowing withdrawal.
Social media: Restricting post visibility based on privacy settings.

Q4. Client–Server Model
Client:  
The device or application (browser, mobile app) that requests services.
Server:  
A machine or program that provides services, processes requests, and sends responses.
Communication:  
Happens via HTTP/HTTPS. The client sends a request → server processes it → server responds with data (e.g., HTML, JSON).

Q5. Three‑Tier Architecture
Presentation Layer:  
The UI/Frontend where users interact.
Application (Business) Layer:  
Contains business logic, rules, and workflows.
Data Layer:  
Manages databases and storage.
Why Used:
Separation of concerns
Scalability
Easier maintenance and testing


Q6. JavaScript as a Backend Language
Performance:  
With Node.js, JavaScript runs on the server using a non‑blocking, event‑driven model, making it efficient for handling many requests.
Ecosystem:  
Huge package ecosystem (npm) with libraries for almost everything.
Popular Frameworks:
Express.js  (lightweight, flexible)
NestJS (structured, scalable)
Next.js  (full‑stack capabilities with SSR)