# Mobile App Development practical exam


## Exam details

Candidates build a working React Native app with navigation, a validated form and a local database, in 3 hours, for 100 marks.

| Item | Detail |
| --- | --- |
| Programme | Diploma in Information Technology, Royal Institute of Management |
| Module | Mobile Application Development (React Native) |
| Assessment | Practical exam, individual |
| Duration | 20 minutes online setup (untimed) + 3 hours offline building + 5-minute demo and viva per candidate |
| Total marks | 100 |
| Weighting | \[as per module descriptor\] |
| Tools | Expo (Expo Go or Android emulator), VS Code, Node.js on lab machines |

### Setup phase (internet ON, 20 minutes, untimed)

Candidates create and test their named project while online; the invigilator then switches the internet off and the 3-hour exam begins.

Every package the exam needs is installed now, including the database. Nothing can be added once the internet is off.

| Package | Used for | Part |
| --- | --- | --- |
| `@react-navigation/native` | Navigation container | B |
| `@react-navigation/native-stack` | Home → Add / Edit screens | B |
| `@react-navigation/bottom-tabs` | Summary tab | B |
| `react-native-screens` | Required by React Navigation | B |
| `react-native-safe-area-context` | Required by React Navigation | B |
| `expo-sqlite` | Local SQLite database (create, read, update, delete) | C, D |

1. Open a terminal in the folder the invigilator names (for example `D:\Exam`).
2. Create the project with your **first name, last name and student ID**, all lowercase, joined by hyphens. Example for Pema Wangmo, ID 02250123: `npx create-expo-app@latest pema-wangmo-02250123 --template blank`
3. Go into the project: `cd pema-wangmo-02250123`
4. Install the navigation packages: `npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs react-native-screens react-native-safe-area-context`
5. Install the database package: `npx expo install expo-sqlite`
6. Open `package.json` and check that all six packages in the table above appear under `dependencies`. If any is missing, run its install command again.
7. Replace the contents of `App.js` with this test, using your own name and ID. It proves navigation and the database both load:

   ```javascript
   import { NavigationContainer } from '@react-navigation/native';
   import * as SQLite from 'expo-sqlite';
   import { Text, View } from 'react-native';
   
   const db = SQLite.openDatabaseSync('setup_test.db');
   
   export default function App() {
     return (
       <NavigationContainer>
         <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
           <Text>Pema Wangmo - 02250123</Text>
           <Text>Setup OK</Text>
         </View>
       </NavigationContainer>
     );
   }
   ```
8. Run `npx expo start` and open the app in the emulator or Expo Go. Your name and “Setup OK” must appear with no red error screen.
9. Raise your hand. The invigilator checks your screen and ticks you off.
10. When everyone is ticked, the invigilator disconnects the internet and the 3-hour timer starts. Packages cannot be installed after this point.

### Instructions to candidates

1. Read the whole paper before you start. Plan your screens on paper during reading time.
2. Work only in the project you created and checked during setup. Do not rename it or create a new one.
3. There is no internet for the whole 3 hours. You may use your own class notes and lab code saved on the computer. AI tools, messaging and code from another candidate are not allowed; copied work receives zero for the whole exam.
4. Start the app with `npx expo start --offline`. Use the emulator, or Expo Go on a phone connected to the lab’s local Wi-Fi.
5. You cannot install new packages during the exam. If something is missing, build it with core React Native components.
6. Save your work often. The app must run at demo time; code that does not run is marked from the source with a cap (see the rubric).
7. Attempt the parts in order. Part C carries the most marks, so do not spend more than 75 minutes on Parts A and B.

