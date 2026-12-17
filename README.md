# Hope4Paws 🐾

**A mobile animal rescue, adoption and community platform built with React Native, Expo and Firebase.**

Hope4Paws is a mobile application designed to connect people with animal rescue services, support animal adoption and encourage community involvement in animal welfare.

The platform provides separate experiences for general users, volunteers and administrators, helping coordinate animal reports, rescue assignments, adoption applications and community engagement.

## 📱 Application Screenshots

Explore the main interfaces of Hope4Paws, covering animal discovery, rescue reporting, adoption management and role-based dashboards.

### 🐾 Animal Listings
Browse animal profiles and explore available pets for adoption.

![Animal Listing - Hope4Paws](screenshots/Animal%20Listing%20-%20Hope4Paws.png)

### 📍 Animal Reporting
Submit animal rescue reports with descriptions, photos and location information.

![Report Animal - Hope4Paws](screenshots/Report%20Animal%20-%20Hope4Paws.png)

### ❤️ Adoption
Explore animal details and access the adoption application process.

![Adoption - Hope4Paws](screenshots/Adoption%20-%20Hope4Paws.png)

### 🐕 Volunteer Dashboard
View assigned rescue tasks, completed cases and volunteer activity.

![Volunteer - Hope4Paws](screenshots/Volunteer%20-%20Hope4Paws.png)

### 🛠️ Admin Dashboard
Monitor rescue reports and manage the platform's administrative operations.

![Admin - Hope4Paws](screenshots/Admin%20-%20Hope4Paws.png)

## ✨ Features

### 👤 General Users
- **Account management:** Register and sign in using email and password.
- **Animal reporting:** Submit animal rescue reports with descriptions, photos and location information.
- **Adoption browsing:** Browse available animals, search by name, filter by species and sort listings.
- **Adoption applications:** Submit applications and track their approval status.
- **Community:** Share animal-related stories and photos, like posts and manage your own posts.
- **Profile management:** Update personal information and profile photos.
- **Adoption history:** View adopted animals and share adoption stories.

### 🐕 Volunteers
- **Volunteer dashboard:** View assigned and completed rescue task statistics.
- **Assigned reports:** View rescue cases assigned to the volunteer.
- **Report details:** Review animal information, photos, descriptions and locations.
- **Navigation assistance:** Open Google Maps directions to reported locations.
- **Task completion:** Update assigned reports when rescue tasks are completed.
- **Availability management:** Manage volunteer availability.
- **Profile management:** Update profile information and profile photos.

### 🛠️ Administrators
- **Dashboard:** Monitor total, pending, assigned and completed reports, as well as volunteer counts.
- **Report management:** Review incoming reports and assign available volunteers.
- **Volunteer management:** View registered volunteers and register new volunteers.
- **Completed reports:** Review completed rescue cases.
- **Adoption management:** Create animal listings and review adoption applications.
- **Application processing:** Approve or reject adoption applications.
- **Notification interface:** View incoming animal reports and receive in-app alerts.
- **Account management:** Access administrator settings and logout.

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Mobile application | React Native, Expo |
| Navigation | Expo Router |
| Programming language | JavaScript |
| Backend services | Firebase |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File storage | Firebase Storage |
| Cloud backend | Firebase Cloud Functions |
| Push notifications | Firebase Cloud Messaging |
| Location services | Expo Location |
| Maps | React Native Maps, Google Maps links |
| Image selection | Expo Image Picker |
| Styling | NativeWind, Tailwind CSS |
| Local persistence | AsyncStorage |

## 🏗️ Backend and Architecture

Hope4Paws uses Firebase as its backend platform.

- **Firebase Authentication** handles email and password authentication.
- **Cloud Firestore** stores user profiles, animal reports, adoption listings, applications and community posts.
- **Firebase Storage** stores uploaded animal and profile images.
- **Cloud Functions** handle backend operations such as volunteer account creation and animal report notifications.
- **Firebase Cloud Messaging** supports volunteer push notifications through backend notification workflows.

The application uses role-based navigation to separate the general user, volunteer and administrator interfaces.

## 🔔 Notification Workflow

The backend includes a Cloud Function triggered when a new animal report is created.

The function:
- Retrieves shelter and volunteer information.
- Uses geographical distance calculations to identify relevant nearby recipients.
- Sends push notifications to matching volunteer devices.
- Sends an email notification to a matching shelter.
- Creates a notification record in Firestore.

Some notification screens and preference controls are UI demonstrations rather than fully connected notification-management features.

## 🔒 Security Considerations

The project uses Firebase Authentication and Firestore Security Rules to restrict database access.

The original development rules allowed unrestricted Firestore access. These were replaced with role-based access restrictions.

The rules and Firebase Storage permissions should be reviewed and tested further before any production deployment. Client-side role-based navigation alone is not an authorization mechanism.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Expo-compatible development environment
- Firebase project
- Expo Go or an appropriate development build

### Installation

Clone the repository:

```bash
git clone https://github.com/Icelemonade22/Hope4Paws.git
```

Navigate into the project:

```bash
cd Hope4Paws
```

Install dependencies:

```bash
npm install
```

Start the Expo development server:

```bash
npx expo start
```

### Firebase Configuration

Configure your own Firebase project before running the application.

The application requires Firebase services for authentication, Firestore and Storage. Cloud Functions and notification workflows require their corresponding backend configuration and credentials.

**Important:** Do not commit private API credentials, service account keys, email passwords or other secrets to the repository. Use appropriate environment configuration and Firebase Secret Manager for backend secrets.

## 📁 Project Structure

```text
Hope4Paws/
│
├── app/
│   ├── (admin)/
│   ├── (app)/
│   ├── (volunteer)/
│   ├── adopt/
│   └── ...
│
├── components/
│   ├── Adopt/
│   ├── Home/
│   ├── Report/
│   └── ...
│
├── config/
│   ├── firebaseConfig.js
│   └── ...
│
├── context/
│   └── authContext.js
│
├── functions/
│   └── ...
│
├── assets/
├── package.json
└── firebase.json
```

## 📌 Project Status

Hope4Paws is a completed academic and portfolio project demonstrating mobile application development, Firebase integration, role-based workflows, animal reporting, volunteer coordination and adoption management.

Some interface elements and notification preferences are demonstrative rather than fully implemented backend features. The project should not be considered production-ready without further security, permission and workflow testing.

## 👨‍💻 Author

**Sulaiman Azman**

- GitHub: [Icelemonade22](https://github.com/Icelemonade22)
- LinkedIn: [Sulaiman Azman](https://www.linkedin.com/in/sulaiman-azman-8a1282293/)

---

*Built as a project focused on using technology to support animal welfare and community involvement.*
