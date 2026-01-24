# WebHoneypot - Educational Security Dashboard & Trap

**WebHoneypot** is a dual-purpose web application designed for educational cybersecurity research. On the surface, it functions as a standard "Secure Portal" with login, signup, and dashboard capabilities. Under the hood, it acts as a **Honeypot**, logging every interaction, failed login attempt, and brute-force attack to a Firebase backend, allowing administrators to analyze attack patterns in real-time.

##  Project Structure

* **`index.html`** - The main entry point. A login page containing "Honey Tokens" (fake credentials exposed in the console) and logic to track failed attempts.
* **`signup.html`** - A registration page that validates password strength and allows for "Admin" account creation using a specific secret key.
* **`dashboard.html`** - The landing page for standard users, displaying cybersecurity awareness content.
* **`admin.html`** - The **Honeypot Control Center**. This dashboard visualizes attack data, manages blocked IPs, and displays analytics using Chart.js.

##  Features

###  For the "Attacker" / User
* **Realistic Authentication:** Fully functional Login and Signup forms with input validation.
* **Security Simulations:**
    * Splash screen warnings after multiple failed login attempts.
    * Simulated IP Blocking (prevents login for a set duration).
    * Password strength meters and matching validation.
* **User Dashboard:** Access to educational cybersecurity content upon successful login.

###  For the Administrator (Honeypot)
* **Attack Monitoring:** Real-time logging of:
    * Usernames and **passwords** attempted (stored for analysis).
    * IP Addresses (simulated/client-side).
    * User Agent strings.
    * Brute force detection (rapid successive attempts).
* **Data Visualization:** Interactive charts showing login attempts over time and common usernames.
* **Active Defense:** Ability to manually or automatically block IP addresses.
* **Honey Tokens:** Fake configuration data (`window.systemConfig`) exposed in the browser console to lure attackers.

##  Technology Stack

* **Frontend:** HTML5, CSS3 (Bootstrap 5), JavaScript (Vanilla).
* **Backend/Database:** Firebase Realtime Database & Firebase Authentication.
* **Visualization:** Chart.js (for admin analytics).

##  Setup & Installation

1.  **Clone or Download** the repository files.
2.  **Firebase Configuration:**
    The files currently contain a demo Firebase configuration. For your own deployment, create a project at [firebase.google.com](https://firebase.google.com) and enable:
    * **Authentication** (Email/Password provider).
    * **Realtime Database** (Set rules to read/write: true for testing, or secure them for production).
    * *Note: Replace the `firebaseConfig` object in all HTML files with your own credentials.*
3.  **Run the Application:**
    Since the app uses ES modules and Firebase SDKs, it is best run on a local web server rather than opening the files directly.
    * Using Python: `python3 -m http.server 8000`
    * Using VS Code: Use the "Live Server" extension.
4.  **Access:**
    * **Login Portal:** `http://localhost:8000/index.html`
    * **Admin Dashboard:** `http://localhost:8000/admin.html`

##  Default Credentials & Keys

### Admin Dashboard Login (`admin.html`)
The admin panel uses a hardcoded check in the client-side code (for demo purposes):
* **Email:** `123@gmail.com`
* **Password:** `123`

### Signup Admin Key (`signup.html`)
To register a new user with "Admin" privileges via the signup form, you must check the "Create administrator account" box and enter the following key:
* **Key:** `honeypot_secure_admin_2025`

### Honey Tokens (`index.html`)
If an attacker inspects the browser console or source code on the login page, they will find these **fake** credentials intentionally placed as a trap:
* **Fake Admin:** `admin@company.com` / `SuperSecure2023!`
* **Fake Database:** `db.company-internal.com`

## ⚠️ Educational Notice & Disclaimer

**This project is for educational and research purposes only.**

1.  **Do not use in a production environment.** The code intentionally logs passwords in plain text to the database for research analysis. This is a severe security violation for a real application.
2.  **Client-Side Logic:** Much of the security logic (IP blocking, Admin validation) is handled client-side JavaScript. A sophisticated attacker could bypass this.
3.  **Data Privacy:** Ensure you comply with all local laws regarding data collection and monitoring if you host this publicly.


