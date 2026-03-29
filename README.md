# 🔥 Weather Station Backend

This project uses **Firebase** as a serverless backend for authentication, real-time data streaming, and historical storage. It powers the live React dashboard at [weather-station-psi-woad.vercel.app](https://weather-station-psi-woad.vercel.app).

## 🗄️ Database Structure

### 1. Realtime Database (RTDB)
- **Path**: `/sensors`
- **Purpose**: Powers the real-time dashboard cards. Updates every 5 seconds from the ESP32.
- **Fields**: `temperature`, `humidity`, `pressure_hPa`, `uv_index`, `timestamp`.

### 2. Cloud Firestore
- **Collection**: `sensor_readings`
- **Purpose**: Stores historical data for charting. Entries added every 30 seconds.
- **ID**: ISO 8601 Timestamp.
- **Collection**: `users`
- **Purpose**: Stores user profiles and display names.

## 🔐 Security Rules

### Realtime Database
```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

### Firestore
```
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## 🎫 Authentication
- **Google Sign-In**: Used for user dashboard access.
- **Anonymous Auth**: Used by the ESP32 for secure data submission.
