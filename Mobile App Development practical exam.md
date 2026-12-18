# Mobile App Development practical exam

Dec 18, 2026 · @kuenga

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

## Scenario: Nu Tracker

Build **Nu Tracker**, an app that helps an RIM student record daily spending in Ngultrum (Nu) and see where the money goes.

Each expense stores these fields:

| Field | Type | Rule |
| --- | --- | --- |
| id | integer | Primary key, auto-increment |
| title | text | Required, for example “Momo at canteen” |
| amount | number (Nu) | Required, greater than 0 |
| category | text | One of: Food, Transport, Stationery, Mobile data, Other |
| date | text (YYYY-MM-DD) | Defaults to today |
| note | text | Optional |

The finished app has three screens:

- **Home**: total spent at the top, a list of expenses (newest first), and an Add button.
- **Add / Edit Expense**: one form used for both adding and editing.
- **Summary**: total spent per category and overall.

All data must be saved in a local SQLite database (`expo-sqlite`) and must still be there after the app is closed and reopened.

## Tasks

The exam has five parts totalling 100 marks; the database work in Part C is worth the most.

### Part A: Project setup and Home screen UI (20 marks)

1. Organise the project into folders: `screens/`, `components/` and `db/`. (3)
2. Build the Home screen with a header card showing **Total spent: Nu X**. (4)
3. Display expenses in a `FlatList`. Each item uses a reusable `ExpenseCard` component showing title, category, amount and date. (8)
4. Show a friendly message such as “No expenses yet. Tap + to add one.” when the list is empty. (2)
5. Style all screens with `StyleSheet`, using consistent colours, spacing and font sizes. (3)

### Part B: Navigation and form (25 marks)

1. Set up React Navigation with a stack navigator (Home → Add / Edit Expense) and a bottom tab or header button that opens Summary. (7)
2. Build the Add / Edit form with controlled `TextInput`s using `useState`. The amount field uses a numeric keyboard. (6)
3. Let the user choose a category with tappable buttons or chips; the selected one is highlighted. (4)
4. Validate before saving: title must not be empty, and amount must be a number greater than 0. Show an error message beside the field, not only in the console. (5)
5. Reuse the same screen for editing: when opened from an existing expense, the form is pre-filled and the button reads “Update”. (3)

### Part C: Database and persistence (35 marks)

1. In `db/database.js`, open the database and create an `expenses` table on app start if it does not exist. (6)
2. **Create**: save a new expense to the database from the form. (6)
3. **Read**: load all expenses on the Home screen, newest first, and refresh the list when returning from the form. (7)
4. **Update**: save changes made on the Edit screen. (6)
5. **Delete**: delete an expense after confirming with an `Alert` (long-press or a delete button). (5)
6. Use parameterised queries (`?` placeholders), not string concatenation, and keep all SQL in `db/database.js`. (3)
7. Data is still present after closing and reopening the app. (2)

### Part D: Summary and filter logic (10 marks)

1. The Summary screen shows the total for each category and the overall total, calculated from the database (SQL `GROUP BY` or JavaScript `reduce`). (6)
2. On Home, add category filter chips (“All” plus each category) that filter the list and update the total shown. (4)

### Part E: Code quality and demo (10 marks)

1. Code is readable: meaningful names, small components, no unused code, short comments on database functions. (4)
2. Live demo and viva with the examiner (5 minutes): show each feature working and answer questions about your own code. (6)

## Submission

Submit one zip file and four screenshots before the 3-hour mark; late uploads are not accepted.

- [ ] Delete the `node_modules` folder, then zip the project as `<StudentID>_<Name>.zip`.
- [ ] Include a `README.md` with your name, student ID, how to run the app, and a list of features completed and not completed.
- [ ] Add four screenshots in a `screenshots/` folder: Home with data, Add form showing a validation error, Edit form pre-filled, Summary.
- [ ] Copy the zip to \[the shared LAN folder / the invigilator’s USB drive\]; there is no internet during the exam.
- [ ] Keep the app running for your demo slot.

## Marking rubric

Mark each criterion on three levels; give full marks only when the feature works in the running app, not just in the code.

| Criterion | Marks | Full | Partial (about half) | Zero |
| --- | --- | --- | --- | --- |
| A. Project structure and Home UI | 20 | Folders used; reusable `ExpenseCard`; FlatList, total and empty state all work; consistent styling | List shows but card not reusable, total missing or styling inconsistent | No list rendered |
| B. Navigation and form | 25 | Stack and Summary navigation work; controlled inputs; category chips; field-level validation; form reused for edit | Navigation works but validation only via console/alert, or separate edit screen | Cannot reach the form |
| C. Database CRUD | 35 | Table created on start; all four CRUD operations work; list refreshes; parameterised SQL in `db/` file; data persists after restart | Some CRUD operations work, or list needs manual reload, or SQL spread across screens | Data held only in `useState`; nothing saved |
| D. Summary and filter | 10 | Correct per-category and overall totals; filter updates list and total | Totals correct but filter missing, or filter works but totals wrong | Neither present |
| E. Code quality and viva | 10 | Clean, commented code; confident explanation of own code | Works but messy; can explain some parts | Cannot explain own code |
| **Total** | **100** |  |  |  |

**Rules for the examiner**

- App does not run at demo time: mark from the source code, capped at 50% of each part.
- Candidate cannot explain a section of their own code in the viva: that section’s marks may be withdrawn and the case referred for academic integrity review.
- Pass mark: \[as per RIM assessment regulations\].

## Examiner notes (not for candidates)

Prepare the lab the day before, use the alternate scenarios to limit copying between neighbours, and run the viva from the question bank below.

### Lab setup checklist

- [ ] Node.js LTS, VS Code and Expo installed on every machine.
- [ ] Check that these packages install quickly during the online setup, and keep a pre-cached copy as a fallback: `@react-navigation/native`, `@react-navigation/native-stack`, `@react-navigation/bottom-tabs`, `react-native-screens`, `react-native-safe-area-context`, `expo-sqlite`.
- [ ] Test one sample project end to end on Expo Go and on the emulator.
- [ ] Keep a spare machine and a backup phone with Expo Go ready.
- [ ] After setup, disconnect the internet (WAN) but keep the lab’s local Wi-Fi/LAN on, so phones running Expo Go can still reach the lab PCs.

### Alternate scenarios (same marks, same structure)

Give neighbouring candidates different sets. Only the fields and wording change; every task and rubric line still applies.

| Set | App | Fields (replacing the expense fields) | Categories | Summary shows |
| --- | --- | --- | --- | --- |
| A | Nu Tracker (expenses) | title, amount (Nu), category, date, note | Food, Transport, Stationery, Mobile data, Other | Total Nu per category |
| B | Library Book Log | title, author, pages, genre, date read, note | Fiction, Textbook, Biography, Dharma, Other | Pages read per genre |
| C | Lab Equipment Loan | item name, quantity, lab, borrower, date, note | Computer Lab 1, Computer Lab 2, Network Lab, Library, Other | Items on loan per lab |

### Viva question bank (pick 2 or 3)

1. Why did you use `useEffect` here, and what does its dependency array do?
2. How does the Home list refresh after you add an expense? What would happen without that?
3. Show the SQL that creates your table. Why is `id` set to auto-increment?
4. Why use `?` placeholders instead of joining strings into the SQL?
5. What is the difference between props and state in your `ExpenseCard`?
6. How does the form know whether it is adding or editing?
7. Where would you change the code to add a new category?
8. If the app had to sync to a server later, which part of your code would change most?

### Suggested time plan for candidates

| Time | Focus |
| --- | --- |
| 0:00–0:15 | Reading and sketching screens (project already created in setup) |
| 0:15–1:30 | Parts A and B |
| 1:30–2:40 | Part C |
| 2:40–3:00 | Part D, README, screenshots, zip and upload |
