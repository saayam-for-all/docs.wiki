## Installing React Native Expo

Expo is a React Native framework used to develop mobile apps for both Android and iOS.

## 1. Install Node.js

- Visit nodejs.org to download and install latest recommended version.

## 2. Install Expo CLI using NPM

- NPM comes bundled with Node.js. Verify its installation by running following command. It will return npm version installed on your machine.

  `npm -v`

- Now install Expo CLI globally.

  `npm install -g expo-cli `

## 3. Create a new React Native project

- Create a new project named NewProject. Following command will create the project in NewProject folder.

  `expo init NewProject`

- Change directory to project directory before running the project

  `cd NewProject`

## 4. Run the React Native project using Expo Go app

- Download and install Expo Go app from App store or Play store on your phone. Initially we are using this app to quickly setup environment. 

- Run the project from the project directory. 

  `npm start`

- Scan the QR code in Expo app on Android. For iPhone, scan QR code with camera or follow the instructions. Make sure the machine and the phone are on the same WiFi network. Alternatively connect the phone to machine with USB cable to run the app.

## 5. Suggested code Editor

- Download and install latest VS Code(Visual Studio Code) version

## 6. Running the app in Android Emulator(Optional)

- Install latest Android Studio. Setup an emulator in 'Virtual Device Manager'. Run/start the emulator before running the React Native code.
- Now run the project.

  `npm start`

- There will be several options shown below the QR code. Press 'a' to run in the Android emulator.
- For more info check [documentation](https://docs.expo.dev/workflow/android-studio-emulator/).