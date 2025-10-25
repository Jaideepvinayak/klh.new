# TODO: Convert React Web App to React Native Android App

## 1. Initialize React Native Project
- [ ] Install Expo CLI globally if not present
- [ ] Create mobile/ subfolder
- [ ] Initialize new Expo project in mobile/

## 2. Install Dependencies
- [ ] Install navigation: @react-navigation/native, @react-navigation/stack
- [ ] Install Firebase: @react-native-firebase/auth, @react-native-firebase/firestore
- [ ] Install other deps: axios, @react-native-async-storage/async-storage, etc.
- [ ] Install UI components if needed (e.g., react-native-elements or custom)

## 3. Port Firebase Setup
- [ ] Convert FirebaseContext.jsx to FirebaseContext.js using react-native-firebase
- [ ] Update imports and methods for mobile SDK

## 4. Adapt Navigation
- [ ] Create App.js with NavigationContainer and Stack Navigator
- [ ] Replace BrowserRouter logic with mobile navigation

## 5. Convert Components
- [ ] Convert App.jsx to App.js (main navigation component)
- [ ] Convert login.jsx to Login.js
- [ ] Convert Register.jsx to Register.js
- [ ] Convert LostAndFound.jsx to LostAndFound.js
- [ ] Convert EventsPage.jsx to EventsPage.js
- [ ] Convert FeedbackPage.jsx to FeedbackPage.js
- [ ] Convert ChatbotWidget.jsx to ChatbotWidget.js
- [ ] Convert all HTML to RN primitives (View, Text, TextInput, TouchableOpacity, etc.)

## 6. Update API Calls
- [ ] Change localhost:5000 to 10.0.2.2:5000 in all components

## 7. Styling Adaptation
- [ ] Convert App.css styles to StyleSheet objects in each component
- [ ] Adapt responsive design for mobile screens

## 8. Mobile-Specific Features
- [ ] Handle keyboard avoidance
- [ ] Add back button handling
- [ ] Implement gestures if needed
- [ ] Add loading indicators and error handling

## 9. Build Configuration
- [ ] Set up Android build in mobile/android/
- [ ] Configure permissions for Firebase and network
- [ ] Update app.json for Expo

## 10. Testing & APK Build
- [ ] Test on Android emulator
- [ ] Fix any issues
- [ ] Build APK using Expo
- [ ] Verify all features work: auth, lost&found, events, feedback, chatbot
