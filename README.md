Here is a comprehensive `README.md` designed specifically for your working codebase. It documents the full-stack architecture, explains the integrated security mechanics, and links directly to the lecture resources.

***

# Secure Bookstore Admin Portal (Lecture 2.12)

This repository hosts a secure, decoupled single-page application (SPA) built using a Spring Boot backend API and a React frontend client. It implements a centralized security architecture utilizing **RSA-signed JSON Web Tokens (JWT)** and **Role-Based Access Control (RBAC)** to govern resource access across both the client and the server.

---

## Key Reference Resources
* **Official Lecture Note:** [CSD230 Lecture 2.12 Document](https://docs.google.com/document/d/1DhrI1Rzfid6JIjqEn25KInra8JPP_VuPjs4_mbB2lfE/edit?usp=sharing)
* **Teacher's Working Repository:** [csd230-lecture2.12-in-class-exercise-fred-carella](https://github.com/fcarella/csd230-lecture2.12-in-class-exercise-fred-carella)

---

## Architectural Overview

The application utilizes a stateless authentication architecture split across three primary pillars:

```
[ React SPA Client ]                              [ Spring Boot API Server ]
       |                                                      |
       |--- 1. POST /api/auth/token (Handshake) ------------->| (Validates credentials,
       |<-- 2. Returns Asymmetric RSA-signed JWT -------------|  encodes "scope" claims)
       |
  (Cached in LocalStorage)
       |
       |--- 3. GET /api/rest/books (Attached via Axios) ----->| (Verifies JWT signature via public key,
       |                                                      |  validates path roles via FilterChain)
       |<-- 4. Returns 200 OK Catalog Data -------------------|
       |
       |--- 5. GET /api/rest/books (Token Expired) ---------->| (Detects invalid timestamp)
       |<-- 6. Returns 401 Unauthorized ----------------------|
       |
 (Axios Response Interceptor wipes storage,
  clears React memory, & redirects with alert)
```

### Pillar 1: Global Identity Context (`AuthProvider.jsx`)
Rather than passing authentication state through deep component structures (prop drilling), the application implements the React Context API:
* **Token Synchronization:** Synchronizes login state automatically between active memory and browser `localStorage`, ensuring sessions persist across manual browser reloads.
* **Client-Side Claim Decoding:** Decodes the token payload in-browser to parse the standard `scope` claim, dynamically identifying if the active user belongs to `ROLE_ADMIN` or `ROLE_USER` with zero network latency.

### Pillar 2: Automated Network Handlers (`axiosConfig.js`)
* **Request Interceptor:** Outbound API requests systematically pull the saved token from storage and attach it to the `Authorization` header. Component files remain completely independent from network header configurations.
* **Response Interceptor:** Monitors incoming API status codes. If a `401` (Expired/Unauthorized) or `403` (Forbidden) occurs on a data route, the client instantly wipes its state and issues a hard redirect to prevent "ghost sessions" on dead credentials.

### Pillar 3: Double-Layered Role-Based Access Control (RBAC)
* **Visual Pruning (Client):** Conditional rendering blocks are enforced inside the navigation headers (`NavBar.jsx`) and catalog entries (`Book.jsx`) to keep restricted administrative options invisible to standard catalog users.
* **Strict Endpoint Restrictions (Server):** Spring Boot enforces verb-level restrictions using Web Security Filter Chains. Modifying operations (`POST`, `PUT`, `DELETE`) are guarded with role checks, returning explicit `403` responses even if UI protections are bypassed.

---

## Getting Started

### Prerequisites
* **Java Development Kit (JDK):** Version 25 or higher
* **Node.js & NPM:** Node v24 or compatible LTS
* **Database:** Runs using a stateless H2 in-memory profile by default (MySQL option available inside Docker configurations).

### Running the Backend (Spring Boot)
1. Open the project root folder in your IDE (e.g., IntelliJ IDEA).
2. Ensure Maven resolves the dependencies listed in `pom.xml`.
3. Locate `src/main/java/app/Application.java` and execute the file.
4. The server initializes on `http://localhost:8080/`. The database seeds automatically with default users on start:
    * **Admin User:** `admin` / `admin` (Assigned role: `ROLE_ADMIN`)
    * **Standard User:** `user` / `user` (Assigned role: `ROLE_USER`)

### Running the Frontend (React + Vite)
1. Open a terminal window and navigate to the `frontend` subdirectory:
   ```bash
   cd frontend
   ```
2. Install the package dependencies:
   ```bash
   npm install
   ```
3. Start the Vite client dev server:
   ```bash
   npm run dev
   ```
4. Access the application in your browser at `http://localhost:5173/`.

---

## Verification & Testing Scenarios

Carry out these testing procedures to observe the security architecture in action:

### 1. Unauthenticated Route Gatekeeping
1. Open an incognito browser window.
2. Attempt to navigate directly to the inventory management route: `http://localhost:5173/inventory`.
3. **Expected Behavior:** The `ProtectedRoute` intercepts the route mount, detects that no credentials reside in memory, and immediately redirects you to the root login screen (`http://localhost:5173/`).

### 2. Role-Based UI Customization
* **Standard User View:** Log in using `user` / `user`.
    * **Expected Behavior:** You are granted access to the catalog viewer. However, the yellow "Admin: Add Book" header link is completely hidden, and individual catalog cards show no "Edit" or "Delete" actions.
* **Administrator View:** Log in using `admin` / `admin`.
    * **Expected Behavior:** The navigation bar reveals the "Admin: Add Book" route, and individual catalog elements render all administrative "Edit" and "Delete" actions.

### 3. Expiration Tracking and "Self-Healing"
In this sandbox environment, the token lifetime has been configured to expire after **10 seconds** [1.2.5], combined with a **0-second clock skew validation window** inside Spring Security to facilitate immediate testing.

1. Log in as an administrator (`admin` / `admin`).
2. Do not click anything; wait **15 seconds** on the home page so the token passes its server-side expiration window.
3. Click **"View Inventory"** in the navigation panel.
4. **Expected Behavior:**
    * React Router changes the route, firing a network request to `/api/rest/books` via the navigation `useEffect` hook.
    * The Spring Boot server rejects the expired token, returning a `401 Unauthorized` response.
    * The Axios Response Interceptor catches the failure, deletes the invalid token from `localStorage`, and instantly redirects you to the home path.
    * The login panel mounts immediately, displaying a yellow **"Security Alert: Your session has expired"** warning box directly below the login form.