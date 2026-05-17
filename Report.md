## 1. Aim

To implement push notifications in a React Native application using Expo, enabling the app to send and receive both local and remote push notifications.

## 2. Objectives

- Configure Expo Notifications in a React Native project.
- Request and handle notification permissions from the user.
- Implement local notifications that trigger without a server.
- Retrieve the Expo push token for remote notification support.
- Handle foreground and background notification events within the app.

## 3. Learning Outcomes

- Set up and configure the expo-notifications package in an Expo project.
- Request notification permissions and handle user responses appropriately.
- Schedule and fire local notifications with custom title and body content.
- Retrieve and display the device's Expo push token for remote notification testing.
- Listen for incoming notifications and update the UI based on received notification data.

## 4. Requirements

### Software Requirements

- Node.js (latest stable version)
- npm
- Expo Go app on a physical Android/iOS device
- Code editor such as Visual Studio Code
- Existing Expo project or a new Expo project created for this practical

### Hardware Requirements

- A computer with internet access
- A smartphone for testing with Expo Go (recommended)

## 5. Procedure

1. Open the existing Expo project or create a new one using npx create-expo-app.
2. Install the expo-notifications package using npx expo install expo-notifications.
3. Configure the app.json file to include notification permissions and Android notification settings.
4. Create a notification handler screen or component that requests notification permissions on app launch.
5. Implement a function to retrieve the Expo push token using Notifications.getExpoPushTokenAsync() and display it on screen.
6. Set up a local notification using Notifications.scheduleNotificationAsync() with a trigger delay of 2 seconds.
7. Add notification listeners using Notifications.addNotificationReceivedListener and Notifications.addNotificationResponseReceivedListener to capture and display the last received notification body.
8. Ensure notification listeners are removed on component unmount to prevent memory leaks.
9. Run the app using npm start and test using Expo Go on a physical device.
10. Tap the "Fire LOCAL notification" button and observe the notification appearing after the 2-second delay.

![alt text](p4.jpeg)

## 9. Observation

- The app successfully requests notification permissions on launch and displays the Expo push token on screen.
- Tapping the "Fire LOCAL notification (2s)" button triggers a local notification that appears after a 2-second delay, displaying the title "Hello from the app" and the body "This is a local notification (no server needed)."
- The last received notification body is displayed on the screen under the "Last received body" label, confirming that the notification listener is functioning correctly.
- The push token field is visible on screen, indicating that the device is ready to receive remote notifications when integrated with a notification server.
- The app handles foreground notifications correctly, showing the notification banner even while the app is open.

## 10. Problems Encountered

**Permission handling:** Initially, the app did not properly check whether notification permissions had already been granted, causing repeated permission prompts. This was resolved by checking the existing permission status before requesting again.

**Physical device requirement:** Expo push tokens cannot be retrieved on simulators or emulators. Testing had to be done exclusively on a physical device using Expo Go, which added constraints to the development workflow.

**Notification not appearing on first launch:** On the first run, the notification did not fire as expected due to missing permission approval. Once permissions were explicitly granted, the notifications worked correctly.

**Memory leaks from listeners:** Forgetting to remove notification listeners on component unmount caused warnings. This was fixed by returning a cleanup function inside the useEffect hook to unsubscribe the listeners.

**Android notification channel configuration:** On Android, notifications require a notification channel to be set up in app.json. Overlooking this initially caused notifications to be silently dropped on Android devices.

## 11. Conclusion

This practical successfully demonstrated how to implement local push notifications in a React Native application using Expo. By configuring the expo-notifications package, requesting permissions, scheduling local notifications, and listening for notification events, the application was able to trigger and display notifications without requiring any backend server.

The exercise highlighted the importance of permission management, proper listener cleanup, and device-specific configurations when working with notifications. Testing on a physical device using Expo Go provided a realistic environment to observe notification behavior in both foreground and background states. Overall, this practical provided a solid foundation for integrating more advanced remote push notification features in future projects.
