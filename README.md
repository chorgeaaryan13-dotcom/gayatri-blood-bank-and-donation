# 🩸 Gayatri Blood Bank & Donation

Gayatri Blood Bank & Donation is a simple web-based blood donation management system designed to connect blood donors with people who need blood. The project provides separate forms for registering blood donors and submitting blood requests, with data stored locally in the browser using **LocalStorage**.

## 📌 Features

* 🩸 Blood donation information
* 👤 Become A Donor registration form
* 🚨 Blood request form
* 🩸 Support for all major blood groups:

  * A+
  * A-
  * B+
  * B-
  * AB+
  * AB-
  * O+
  * O-
* 💾 Data storage using browser LocalStorage
* 👥 Display of recent blood donors
* 🚨 Display of recent blood requests
* 🗑️ Delete donor and blood request records
* 🖼️ Blood donation image carousel
* 📱 Responsive design for mobile devices
* 🔗 Navigation between Home, Donor Registration, and Blood Request pages
* ✨ Smooth scrolling and interactive UI

## 🛠️ Technologies Used

* **HTML5** – Structure of the website
* **CSS3** – Styling, gradients, responsive design and animations
* **JavaScript** – Form handling, carousel, LocalStorage and dynamic content
* **LocalStorage** – Storing donor and blood request information
* **Font Awesome** – Icons
* **Unsplash** – Blood donation images

## 📂 Project Structure

```text
Gayatri-Blood-Bank/
│
├── index.html
├── donor.html
├── need-blood.html
└── README.md
```

## 📄 Pages

### 🏠 Home Page

The home page provides information about the blood bank, latest updates, recent donors, recent blood requests, reasons to donate blood, and contact information.

It also includes an image carousel that automatically changes images every 3 seconds.

### ❤️ Become A Donor

The donor registration page allows users to enter:

* Full Name
* Email
* Phone Number
* Blood Type
* Additional Notes

After submitting the form, donor information is saved in the browser's LocalStorage.

### 🚨 Need Blood

The blood request page allows users to submit:

* Full Name
* Email
* Phone Number
* Required Blood Type
* Location/City
* Urgency Details

The request is stored separately in LocalStorage using the `bloodRequests` key.

## 💾 Data Storage

This project does not require a backend database.

Donor information is stored using:

```javascript
localStorage.setItem('donors', JSON.stringify(donors));
```

Blood requests are stored using:

```javascript
localStorage.setItem('bloodRequests', JSON.stringify(requests));
```

The home page retrieves these records and dynamically displays them.

## 🔄 How It Works

```text
User
  │
  ├── Become A Donor
  │       │
  │       └── Submit Form
  │              │
  │              └── LocalStorage
  │
  └── Need Blood
          │
          └── Submit Request
                 │
                 └── LocalStorage
                         │
                         ▼
                    Home Page
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
        Recent Donors        Blood Requests
```

## 🎯 Project Objective

The main objective of this project is to create a simple and user-friendly platform that helps manage blood donor information and blood requirements.

It demonstrates how HTML, CSS and JavaScript can be combined to build a functional web application without requiring a server-side database.

## 🌟 Future Improvements

The project can be further improved by adding:

* 🔐 User authentication and login
* ☁️ Cloud/database storage
* 📍 Location-based donor searching
* 📧 Email notifications
* 📱 SMS notifications
* 🔎 Search donors by blood group and location
* 👨‍💼 Admin dashboard
* 🛡️ Better data privacy and security
* 🌐 Backend API integration

## 📞 Contact

**Gayatri Blood Bank & Donation**

* Email: [Gayatri@bloodbank.com](mailto:Gayatri@bloodbank.com)
* Phone: +91 9323504580
* Location: Vashi Naka, Opp. Dazzle Bliss, Chembur, Mumbai

## 👨‍💻 Developer

**AARYAN CHORGE**

## 📜 License

This project is created for educational and project purposes.
