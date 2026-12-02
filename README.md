# Kitchen Schedule v3.5 — Project Documentation

**Developed by Caio Gomes · © 2026 · DoubleTree by Hilton Milford (F&B)**

Weekly staff scheduling web app for hotel kitchens. Single-file manager app (`index.html`) + read-only employee portal (`employee/index.html`) hosted on **GitHub Pages**, with **Firebase Authentication** and **Cloud Firestore**.

---

## 1. Repository Structure (GitHub Pages)

```text
kitchen-schedule/
├── index.html            → Manager Portal (https://ccesargo.github.io/kitchen-schedule/)
├── employee/
│   └── index.html        → Employee Read-Only View (https://ccesargo.github.io/kitchen-schedule/employee/)
└── README.md             → Documentation & Firestore Rules
```

---

## 2. Employee Read-Only View (`employee/index.html`)

- **Zero Login Required:** Staff access `https://ccesargo.github.io/kitchen-schedule/employee/` directly on their phones without creating an account or entering a password.
- **Privacy by Design:** Hotel occupancy numbers (`Occupied Rooms`, `Occ %`, `Arrivals`, `Departures`), manager emails, audit logs, and user lists are completely hidden from the employee portal.
- **Staff-Friendly Tools:**
  - **Quick Name Search / Filter:** Employees can pick their name to highlight only their own 7-day schedule (`Sun–Sat`) with total scheduled hours (saved automatically on their phone).
  - **Card View & 7-Day Grid View (`☰` / `⊞`):** Switch between daily cards and the full weekly matrix.
  - **Multi-Kitchen Support:** Automatically loads the default kitchen, or accepts `?k=<kitchen_id>` in the URL (e.g., `.../employee/?k=k_123456`) and displays a kitchen switcher if multiple kitchens exist.
  - **Direct Link Generator in Manager App:** Managers can copy the Employee View link directly from their Account Menu (`🔗 Copy Employee View Link`).

---

## 3. Firestore Security Rules (REQUIRED)

Go to **Firebase Console → Firestore Database → Rules**, replace everything with the rules below, and click **Publish**:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isSignedIn() {
      return request.auth != null;
    }
    function isAdmin() {
      return isSignedIn() && request.auth.token.email == 'ccesargo@gmail.com';
    }

    // Public read-only access ONLY to kitchen list & weekly schedules (for Employee View)
    match /schedules/kitchens {
      allow read: if true;
      allow write: if isAdmin();
    }

    // Restricted admin/manager metadata (NO public read)
    match /schedules/registeredUsers {
      allow read, write: if isSignedIn();
    }
    match /schedules/blocklist {
      allow read: if isSignedIn();
      allow write: if isAdmin();
    }
    match /schedules/permissions {
      allow read: if isSignedIn();
      allow write: if isAdmin();
    }
    match /schedules/activityLog {
      allow read, write: if isSignedIn();
    }

    // Kitchen schedules & weekly subcollections (Public read for staff, authenticated write for managers)
    match /schedules/{kitchenDoc} {
      allow read: if kitchenDoc.matches('kitchen_.*');
      allow write: if isSignedIn();

      match /weeks/{weekId} {
        allow read: if kitchenDoc.matches('kitchen_.*');
        allow write: if isSignedIn();
      }
    }
  }
}
```

---

## 4. Deploying on GitHub Pages + Firebase

1. **Firebase Firestore Rules:** Publish the updated rules from Section 3 so `employee/index.html` can read the schedule while keeping admin logs/users private.
2. **GitHub Pages:** Upload `index.html`, `README.md`, and the `employee/` folder (containing `employee/index.html`) to your `kitchen-schedule` repository (`main` branch).
3. **Firebase Authorized Domains:** Ensure `ccesargo.github.io` is added under **Authentication → Settings → Authorized domains**.
