# Hope4Paws 🐾

**A mobile animal rescue, adoption and community platform built with React Native, Expo and Firebase.**

Hope4Paws is a mobile application designed to connect people with animal rescue services, facilitate animal adoption and encourage community involvement in animal welfare.

The platform provides dedicated experiences for general users, volunteers and administrators, supporting animal rescue reporting, volunteer coordination, adoption applications and community engagement.

## 📱 Application Screenshots

Explore Hope4Paws' main interfaces, showcasing animal discovery, rescue reporting, adoption workflows and role-based dashboards.

| Animal Listings | Animal Reporting |
|:---:|:---:|
| Browse animal profiles and available pets for adoption. | Submit rescue reports with photos and location information. |
| ![Animal Listings](screenshots/Animal%20Listing%20-%20Hope4Paws.png) | ![Animal Reporting](screenshots/Report%20Animal%20-%20Hope4Paws.png) |

| Adoption | Volunteer Dashboard |
|:---:|:---:|
| View animal details and access the adoption application process. | View assigned rescue tasks and completed cases. |
| ![Adoption](screenshots/Adoption%20-%20Hope4Paws.png) | ![Volunteer Dashboard](screenshots/Volunteer%20-%20Hope4Paws.png) |

### 🛠️ Admin Dashboard

Monitor rescue reports and manage the platform's administrative operations.

![Admin Dashboard](screenshots/Admin%20-%20Hope4Paws.png)

## ✨ Features

### 👤 General Users

- **Account Management:** Register and sign in using email and password.
- **Animal Reporting:** Submit animal rescue reports with descriptions, photos and location information.
- **Adoption Browsing:** Browse available animals, search by name, filter by species and sort listings.
- **Adoption Applications:** Submit adoption applications and track their approval status.
- **Community Engagement:** Share animal-related stories and photos, like posts and manage personal posts.
- **Profile Management:** Update personal information and profile photos.
- **Adoption History:** View adopted animals and share adoption stories.

### 🐕 Volunteers

- **Volunteer Dashboard:** View assigned and completed rescue task statistics.
- **Assigned Reports:** Access rescue cases assigned to the volunteer.
- **Report Details:** Review animal information, photos, descriptions and reported locations.
- **Navigation Assistance:** Open Google Maps directions to reported animal locations.
- **Task Completion:** Update assigned reports when rescue tasks are completed.
- **Availability Management:** Manage volunteer availability.
- **Profile Management:** Update profile information and profile photos.

### 🛠️ Administrators

- **Administrative Dashboard:** Monitor total, pending, assigned and completed rescue reports, along with volunteer counts.
- **Report Management:** Review incoming reports and assign available volunteers.
- **Volunteer Management:** View registered volunteers and create new volunteer accounts.
- **Completed Reports:** Review completed rescue cases.
- **Animal Listing Management:** Create and manage animal listings for adoption.
- **Adoption Application Management:** Review, approve or reject adoption applications.
- **Notification Interface:** View incoming animal reports and access in-app alerts.
- **Account Management:** Access administrator settings and log out.

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Mobile Development | React Native, Expo |
| Navigation | Expo Router |
| Programming Language | JavaScript |
| Backend Platform | Firebase |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File Storage | Firebase Storage |
| Backend Functions | Firebase Cloud Functions |
| Push Notifications | Firebase Cloud Messaging (FCM) |
| Location Services | Expo Location |
| Maps Integration | React Native Maps, Google Maps |
| Image Selection | Expo Image Picker |
| Styling | NativeWind, Tailwind CSS |
| Local Data Persistence | AsyncStorage |

## 🏗️ Backend and Architecture

Hope4Paws uses Firebase as its backend platform to support authentication, data management, file storage and server-side operations.

- **Firebase Authentication:** Handles email and password authentication for application users.
- **Cloud Firestore:** Stores user profiles, animal rescue reports, adoption listings, applications and community posts.
- **Firebase Storage:** Stores uploaded animal images and user profile photos.
- **Firebase Cloud Functions:** Handles server-side operations, including volunteer account creation and automated animal report notifications.
- **Firebase Cloud Messaging (FCM):** Supports push notifications sent to matching volunteer devices through backend notification workflows.

The application uses role-based navigation to provide separate interfaces for general users, volunteers and administrators.

## 🔔 Notification Workflow

Hope4Paws includes a Firebase Cloud Function triggered when a new animal rescue report is created.

The notification workflow:

1. Retrieves shelter and volunteer information from Firestore.
2. Calculates geographical distances to identify relevant nearby recipients within a 15 km radius.
3. Sends push notifications to matching volunteer devices through Firebase Cloud Messaging (FCM).
4. Sends an email notification to the first matching shelter.
5. Creates a notification record in Cloud Firestore.

Some notification screens and preference controls are UI demonstrations rather than fully connected notification-management features.

## 🔒 Security Considerations

Hope4Paws uses Firebase Authentication and Firestore Security Rules to manage authentication and restrict database access.

During development, the original Firestore rules allowed unrestricted read and write access. These were replaced with rules introducing authentication and role-based access restrictions.

Security considerations include:

- Restricting Firestore access based on authentication and user roles.
- Preventing unauthorised users from accessing administrative operations.
- Reviewing Firebase Storage security rules to protect uploaded files.
- Testing database permissions and application workflows before production deployment.

Client-side role-based navigation is not a substitute for server-side authorisation.

**Note:** The project's security rules and Storage permissions require further review and testing before production use.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Expo-compatible development environment
- Firebase project
- Expo Go or an appropriate development build

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Icelemonade22/Hope4Paws.git
   ```

2. Navigate into the project directory:

   ```bash
   cd Hope4Paws
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure your Firebase project settings.

5. Start the Expo development server:

   ```bash
   npx expo start
   ```

### Firebase Configuration

Before running the application, configure your own Firebase project.

The application requires the following Firebase services:

- Firebase Authentication
- Cloud Firestore
- Firebase Storage

Cloud Functions and notification workflows also require their corresponding backend configuration and credentials.

**Security Notice:** Do not commit private API credentials, service account keys, email passwords or other secrets to the repository. Use appropriate environment configuration and Firebase Secret Manager for backend secrets.

## 📁 Project Structure

```text
Hope4Paws/
│
├── app/                    # Application screens and route groups
│   ├── (admin)/            # Administrator screens
│   ├── (app)/              # General user screens
│   ├── (volunteer)/        # Volunteer screens
│   ├── adopt/              # Adoption-related screens
│   └── ...
│
├── components/             # Reusable UI components
│   ├── Adopt/
│   ├── Home/
│   ├── Report/
│   └── ...
│
├── config/                 # Firebase and application configuration
│   ├── firebaseConfig.js
│   └── ...
│
├── context/                # Application-wide context and state
│   └── authContext.js
│
├── functions/              # Firebase Cloud Functions
│   └── ...
│
├── assets/                 # Images and static resources
│
├── package.json            # Project dependencies and scripts
└── firebase.json           # Firebase project configuration
```

## 📌 Project Status

Hope4Paws is a completed academic and portfolio project demonstrating mobile application development, Firebase integration, role-based workflows, animal rescue reporting, volunteer coordination and adoption management.

Some interface elements and notification preferences remain demonstrative rather than fully implemented backend features. Further security reviews, permission testing and workflow validation are required before the application can be considered production-ready.

## 👨‍💻 Author

**Sulaiman Azman**

- GitHub: [Icelemonade22](https://github.com/Icelemonade22)
- LinkedIn: [Sulaiman Azman](https://www.linkedin.com/in/sulaiman-azman-8a1282293/)

---

*Built as a project focused on using technology to support animal welfare and community involvement.*
