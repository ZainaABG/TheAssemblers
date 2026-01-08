# The Assemblers - Service Booking Platform 🛠️

**The Assemblers** is a comprehensive web-based prototype designed to connect homeowners with verified professionals for services such as plumbing, HVAC, electrical work, and cleaning. 
The platform demonstrates a complete user journey from authentication and service browsing to booking management and payment processing.

## 🚀 Key Features

### 1. Authentication & User Management

* **Role-Based Login:** Simulated routing for Clients, Assemblers, and Admins (`login2.html`).
* **Sign Up Flow (`signup2.html`):** User registration with form validation (password matching, age restrictions, and regex patterns for passwords).
* **Password Recovery:** Multi-step flow: Forgot Password  OTP Verification  New Password.

### 2. Service Browsing & Booking Flows

* **Public Service View (`service.html`):**
* Visible to non-logged-in users.
* **Interactive Tooltips:** "Learn More" buttons reveal detailed service inclusions and price ranges (e.g., "Plumbing: 40–100 JOD").
* **Access Control:** Clicking "Book Now" triggers a popup prompting the user to Log In or Sign Up.


* **Client Booking View (`serviceClient.html`):**
* Accessible after client login.
* **Advanced Booking UI:** Pop-up interface to select **Date**, **Time Slot** (9:00 AM - 4:00 PM), and specific **Assembler** (e.g., Ahmad Yousef, Sara Ahmed).
* **Visual Feedback:** A **confetti animation** plays upon successfully adding a service to the cart.



### 3. Client Dashboard (`index.html`)

* **Booking Management:** Track Past, Pending, and Upcoming bookings.
* **Progress Tracking:** Visual status bar for active jobs (Accepted  On The Way  On Site  Completed).
* **Profile Editing:** Modal-based profile updates.

### 4. Admin & Assembler Dashboards

* **Assembler:** Manage incoming job requests (Accept/Reject), view schedule on Google Calendar integration, and update job status.
* **Admin:** Overview of platform statistics, user management (Ban/Approve), and announcement creation.

## 📂 Project Structure

```
/root
├── main.html                 # Landing Page (Entry Point)
├── login2.html               # Login Page
├── signup2.html              # Sign Up Page (Form validation included)
├── forgot2.html              # Forgot Password - Method Selection
├── OTP.html                  # OTP Verification Step
├── newpass.html              # New Password Creation
│
├── index.html                # Client Dashboard (Main Hub)
├── service.html              # Public Service Listing (Prompts login)
├── serviceClient.html        # Client Booking Page (Interactive booking flow)
├── checkout.html             # Checkout Summary Page
├── payment.html              # Payment Gateway (Virtual Card Visualization)
│
├── Assembler dashboard.html  # Assembler Workspace
├── Admin dashboard.html      # Admin Control Panel
├── Application.html          # Job Application for new Assemblers
├── OurAssemblers.html        # Team Showcase Page
│
├── css/
│   ├── main-styles.css       # Core app styling
│   ├── auth-styles.css       # Authentication pages styling
│   ├── design.css            # Additional design utilities
│   ├── admin-dashboard.css   # Admin specific styles
│   └── assembler-dashboard.css # Assembler specific styles
│
└── js/
    ├── login.js              # Auth routing logic
    └── script.js             # General UI & Booking logic

```

## 🚀 How to Run & Test

1. **Start:** Open **`main.html`** in your browser.
2. **Test Public Flow:**
* Navigate to **Services** (via sidebar).
* Click "Book Now" on any card to see the "Account Required" popup.


3. **Test Client Flow:**
* Go to **Log In** (`login2.html`).
* Use Client Credentials (see below) or click "Sign Up" to see `signup2.html`.
* Once logged in, navigate to **Services** (redirects to `serviceClient.html`).
* Click "Book Now"  Select Date/Time/Assembler  "Add to Cart" to see the confetti effect.


4. **Checkout:** Proceed to `checkout.html` and then `payment.html` to test the virtual credit card interaction.

## 🔐 Test Credentials (Simulated)

| Role | Username | Password | Access File |
| --- | --- | --- | --- |
| **Client** | `client@gmail.com` | `Client` | `index.html` |
| **Assembler** | `assembler@gmail.com` | `Assembler` | `Assembler dashboard.html` |
| **Admin** | `Admin@gmail.com` | `Administrator` | `Admin dashboard.html` |

## 🎨 Design System

* **Primary Yellow:** `#FEBC11` / `#FFBF00` (Buttons, Highlights)
* **Primary Blue:** `#29A1CC` / `#0099cc` (Footer, Accents)
* **Background:** `#FFFFFF` (Main), `#E8E6D8` (Cards)
* **Typography:** Roboto, Segoe UI.

## 📄 License
© All copyrights go to **The Assemblers**.
