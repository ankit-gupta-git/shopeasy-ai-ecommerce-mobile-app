# ShopEasy AI - Modern E-Commerce Solution

ShopEasy AI is a full-stack e-commerce mobile application designed for a seamless and intuitive shopping experience. Built with React Native (Expo) and a robust Node.js/Express backend, it features real-time category filtering, secure authentication, and interactive maps for delivery.

---

## Key Features

- **Secure Authentication**: Seamless login and signup with encrypted password handling.
- **Smart Browsing**: Dynamic product listings with category filtering and real-time search.
- **Cart Management**: Add, remove, and manage products with immediate price updates.
- **Interactive Maps**: Integrated React Native Maps for precise location selection during checkout.
- **Rich UI/UX**: Smooth animations using Lottie and a premium design system.
- **Order History**: Keep track of all previous transactions in one place.

---

## Technology Stack

### Frontend
- **Framework**: React Native with Expo SDK
- **Navigation**: React Navigation (Stack & Bottom Tabs)
- **Styling**: React Native Paper & Vector Icons
- **HTTP Client**: Axios
- **State/Storage**: AsyncStorage for persistent sessions

### Backend
- **Runtime**: Node.js & Express.js
- **Database**: MongoDB (Atlas) with Mongoose ODM
- **Security**: bcryptjs for hashing & JWT for session management
- **Architecture**: RESTful API design

---

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites
- [Node.js](https://nodejs.org/) (v16+)
- [Expo Go](https://expo.dev/expo-go) app installed on your mobile device (iOS/Android).

### Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/ankit-gupta-git/shopeasy-ai-ecommerce-mobile-app.git
   cd shopeasy-ai-ecommerce-mobile-app
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install
   # Create a .env file and add your MongoDB URI: MONGO_URI=your_uri
   npm start
   ```

3. **Setup Frontend**
   ```bash
   cd ../frontend
   npm install
   # Update the BASE_URL in frontend/src/api.js to your machine's IP address
   npx expo start
   ```

---

## Running the App

1. Start the backend and frontend as described above.
2. Open the **Expo Go** app on your phone.
3. Scan the QR code displayed in your terminal.
4. Access the ShopEasy experience on your mobile device.

---

## API Reference

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/users/signup` | `POST` | Register a new account |
| `/api/users/login` | `POST` | Authenticate user |
| `/api/products` | `GET` | Fetch all products |
| `/api/category` | `GET` | List all categories |
| `/api/cart` | `POST` | Process cart transactions |

---

## Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

*Developed by [Ankit Gupta](https://github.com/ankit-gupta-git)*
