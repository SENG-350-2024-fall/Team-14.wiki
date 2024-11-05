## Architectural Tactic for Availability

Work through the checklist to decide how to address your system's quality attribute of Availability. Select appropriate architectural tactics to ensure availability based on your decisions. Your architecture should use at least five architectural availability tactics. Implement the code for these five architectural tactics in your project. On your Wiki, create a section "Architecture Tactics - Availability" where you (1) include your checklist or set of questions/criteria to assess and evaluate architecture tactic, (2) the architecture tactic you selected, (3) how this tactic is manifested in your design, and (4) how you plan to test whether your quality attribute objective will be met. 

![image](https://github.com/user-attachments/assets/c5167eba-16ad-4374-9767-44c134ce4c97)


## Design Patterns

For your project, identify and plan at least five design patterns in your design and system. It should be a pattern that you implement. On your Wiki, create a section, "Design Patterns," where you describe each design pattern in general and how they manifest in your design and system. Implement the code for these five design patterns in your project.

LIAM PUT COPILOT HERE:

liamtannerr: @terminal /explain #terminalSelection

Terminal: It looks like you are trying to create a new Git branch with a name that includes spaces and special characters. In Git, branch names should not contain spaces or certain special characters. You can use underscores or hyphens instead.

Here is the corrected command:

```bash
git checkout -b Liam_and_Isaac_Frontend
```

This will create a new branch named `Liam_and_Isaac_Frontend`.

liamtannerr: @terminal /explain #terminalSelection

Terminal: The error you are encountering is due to insufficient permissions to write to the 

node_modules

 directory. You can resolve this by running the command with `sudo` to grant the necessary permissions:

```bash
sudo npm install -g yarn
```

You will be prompted to enter your password. This should allow the installation to proceed without permission issues.

liamtannerr: I want to create a new branch of my team14 repository so that I can create a new landing page for when someone is waiting for their virtual triage to be seen

GitHub Copilot: To create a new branch in your `team14` repository for the new landing page, follow these steps:

1. Open your terminal.
2. Navigate to your `team14` repository directory.
3. Create a new branch with a descriptive name.

Here is the command to create a new branch:

```bash
git checkout -b landing-page-waiting-room
```

This will create and switch to a new branch named `landing-page-waiting-room`. You can now start working on your new landing page in this branch.

liamtannerr: So once i use that command and then push my changes, they will be saved on that branch rather than the main branch?

GitHub Copilot: Yes, that's correct. When you create a new branch and switch to it using the `git checkout -b <branch-name>` command, any changes you make and push will be saved to that branch rather than the main branch.

Here are the steps to push your changes to the new branch:

1. Create and switch to the new branch:
    ```bash
    git checkout -b landing-page-waiting-room
    ```

2. Make your changes in the code.

3. Add your changes to the staging area:
    ```bash
    git add .
    ```

4. Commit your changes:
    ```bash
    git commit -m "Create new landing page for virtual triage waiting room"
    ```

5. Push your changes to the remote repository:
    ```bash
    git push origin landing-page-waiting-room
    ```

This will push your changes to the `landing-page-waiting-room` branch on the remote repository.

liamtannerr: Can you see the file that I'm currently working on called patientWaiting.js

GitHub Copilot: Yes, I can see the excerpt from your 

patientWaiting.js

 file. It defines a React functional component named [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%226e497f04-b3ea-4026-a4a7-043ed272dec0%22%5D "Go to definition"). This component renders a waiting room message and includes a placeholder for a spinner or loading animation.

Would you like any specific modifications or additions to this file?

liamtannerr: how can I know what my options for spinner/ loading animations are

GitHub Copilot: There are several options for adding spinners or loading animations to your React component. Here are a few popular methods:

1. **CSS Spinner**: You can create a spinner using CSS animations.
2. **React Spinner Libraries**: Use a library like `react-spinners` or `react-loader-spinner`.
3. **SVG or GIF**: Use an SVG or GIF image as a spinner.

### Option 1: CSS Spinner

Add the following CSS to your stylesheet:

```css
.spinner {
  border: 16px solid #f3f3f3; /* Light grey */
  border-top: 16px solid #3498db; /* Blue */
  border-radius: 50%;
  width: 120px;
  height: 120px;
  animation: spin 2s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
```

Then, use the [`spinner`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A7%2C%22character%22%3A28%7D%7D%5D%2C%22b8ce522a-be64-4a66-83aa-b48be63c1cf0%22%5D "Go to definition") class in your component:

```javascript
const PatientWaiting = () => {
    return (
        <div className="patient-waiting">
            <h1>Waiting Room</h1>
            <p>Please wait while a healthcare professional assesses your triage.</p>
            <div className="spinner"></div>
        </div>
    );
};
```

### Option 2: React Spinner Libraries

#### Using `react-spinners`

1. Install the library:
    ```bash
    npm install react-spinners
    ```

2. Import and use a spinner in your component:

    ```javascript
    import { ClipLoader } from 'react-spinners';

    const PatientWaiting = () => {
        return (
            <div className="patient-waiting">
                <h1>Waiting Room</h1>
                <p>Please wait while a healthcare professional assesses your triage.</p>
                <ClipLoader color="#3498db" loading={true} size={150} />
            </div>
        );
    };
    ```

#### Using `react-loader-spinner`

1. Install the library:
    ```bash
    npm install react-loader-spinner
    ```

2. Import and use a spinner in your component:

    ```javascript
    import { TailSpin } from 'react-loader-spinner';

    const PatientWaiting = () => {
        return (
            <div className="patient-waiting">
                <h1>Waiting Room</h1>
                <p>Please wait while a healthcare professional assesses your triage.</p>
                <TailSpin color="#3498db" height={80} width={80} />
            </div>
        );
    };
    ```

### Option 3: SVG or GIF

1. Add an SVG or GIF file to your project.
2. Import and use it in your component:

    ```javascript
    import spinner from './spinner.svg'; // or './spinner.gif'

    const PatientWaiting = () => {
        return (
            <div className="patient-waiting">
                <h1>Waiting Room</h1>
                <p>Please wait while a healthcare professional assesses your triage.</p>
                <img src={spinner} alt="Loading..." />
            </div>
        );
    };
    ```

Choose the option that best fits your needs and project setup.

liamtannerr: how can i now preview this page?

GitHub Copilot: To preview the [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A6%7D%7D%5D%2C%22274fb471-4789-41af-8988-e54c3057099f%22%5D "Go to definition") component, you need to ensure it is rendered within your application. Here are the steps to do that:

1. **Ensure the component is used in your application**:
   Make sure the [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A6%7D%7D%5D%2C%22274fb471-4789-41af-8988-e54c3057099f%22%5D "Go to definition") component is imported and used in a parent component or your main application file (e.g., `App.js`).

   ```javascript
   import React from 'react';
   import PatientWaiting from './components/patientWaiting';

   const App = () => {
       return (
           <div className="App">
               <PatientWaiting />
           </div>
       );
   };

   export default App;
   ```

2. **Start your development server**:
   If you are using Create React App or a similar setup, you can start your development server to preview the changes.

   ```bash
   npm start
   ```

   This command will start the development server and open your application in the default web browser. You should be able to see the [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A6%7D%7D%5D%2C%22274fb471-4789-41af-8988-e54c3057099f%22%5D "Go to definition") component rendered on the page.

3. **Navigate to the appropriate route**:
   If your application uses React Router or a similar routing library, ensure you navigate to the route where the [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A6%7D%7D%5D%2C%22274fb471-4789-41af-8988-e54c3057099f%22%5D "Go to definition") component is rendered.

   ```javascript
   import React from 'react';
   import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
   import PatientWaiting from './components/patientWaiting';

   const App = () => {
       return (
           <Router>
               <Switch>
                   <Route path="/waiting-room" component={PatientWaiting} />
                   {/* Other routes */}
               </Switch>
           </Router>
       );
   };

   export default App;
   ```

   Then, navigate to `http://localhost:3000/waiting-room` in your browser to see the [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A6%7D%7D%5D%2C%22274fb471-4789-41af-8988-e54c3057099f%22%5D "Go to definition") component.

By following these steps, you should be able to preview the [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FpatientWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A6%7D%7D%5D%2C%22274fb471-4789-41af-8988-e54c3057099f%22%5D "Go to definition") component in your application.

liamtannerr: liamtanner@w134-87-173-195 Team-14 % npm start
npm error code ENOENT
npm error syscall open
npm error path /Users/liamtanner/Downloads/Seng350/Team-14/package.json
npm error errno -2
npm error enoent Could not read package.json: Error: ENOENT: no such file or directory, open '/Users/liamtanner/Downloads/Seng350/Team-14/package.json'
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: /Users/liamtanner/.npm/_logs/2024-10-30T23_47_00_887Z-debug-0.log

GitHub Copilot: The error indicates that the `package.json` file is missing from your project directory. This file is essential for running npm commands as it contains metadata about your project and its dependencies.

Here are the steps to resolve this issue:

1. **Ensure you are in the correct directory**:
   Make sure you are in the root directory of your project where the `package.json` file should be located.

   ```bash
   cd /Users/liamtanner/Downloads/Seng350/Team-14
   ```

2. **Check for the `package.json` file**:
   Verify that the `package.json` file exists in the directory. If it doesn't, you may need to create it or restore it from version control.

   ```bash
   ls
   ```

3. **Create a `package.json` file if missing**:
   If the `package.json` file is missing, you can create a new one using the following command:

   ```bash
   npm init
   ```

   Follow the prompts to set up your `package.json` file.

4. **Install dependencies**:
   If you have a `package.json` file but no `node_modules` directory, you need to install the dependencies:

   ```bash
   npm install
   ```

5. **Start the development server**:
   Once the `package.json` file is in place and dependencies are installed, you can start the development server:

   ```bash
   npm start
   ```

If you have a backup or version control system like Git, you can also restore the `package.json` file from there.

liamtannerr: i navigated to the right directory and ran npm start but there's only a homepage, a login page and a register page

GitHub Copilot: It looks like there is a typo in your 

App.js

 file. The component name should be `PatientWaiting` with a capital `P`, matching the import statement. You also need to import the `PatientWaiting` component at the top of your file.

Here is the corrected 

App.js

:

```javascript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Login from './components/Login';
import Register from './components/Register';
import Homepage from './components/Homepage';
import EDNavbar from './components/EDNavbar';
import PatientWaiting from './components/PatientWaiting'; // Import the PatientWaiting component

function App() {
  return (
    <Router>
      <EDNavbar />
      <div className="container">
        <Routes>
          <Route path="/" element={<Homepage />} />
          <Route path="/login" element={<Login />} />
          <Route path="/register" element={<Register />} />
          <Route path="/patientWaiting" element={<PatientWaiting />} /> {/* Corrected component name */}
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

After making these changes, save the file and restart your development server:

```bash
npm start
```

Now, navigate to `http://localhost:3000/patientWaiting` in your browser to see the `PatientWaiting` component.

liamtannerr: @workspace /explain File name '/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/components/PatientWaiting.js' differs from already included file name '/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/components/patientWaiting.js' only in casing.
  The file is in the program because:
    Root file specified for compilation
    Imported via './components/PatientWaiting' from file '/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/App.js'

Workspace: 

liamtannerr: @workspace /explain File name '/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/components/PatientWaiting.js' differs from already included file name '/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/components/patientWaiting.js' only in casing.
  The file is in the program because:
    Root file specified for compilation
    Imported via './components/PatientWaiting' from file '/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/App.js'

Workspace: The error you're encountering is due to a case sensitivity issue in your import statement. JavaScript and many file systems are case-sensitive, meaning [`PatientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2FApp.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A6%2C%22character%22%3A7%7D%7D%5D%2C%227e5e9e82-6242-4a20-a7d8-f4d831125755%22%5D "Go to definition") and [`patientWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2FApp.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A24%7D%7D%5D%2C%227e5e9e82-6242-4a20-a7d8-f4d831125755%22%5D "Go to definition") are considered different files.

To resolve this, ensure that the import statement in your 

App.js

 file matches the exact casing of the file name. Since your file is named [`PatientWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2FApp.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A6%2C%22character%22%3A7%7D%7D%5D%2C%227e5e9e82-6242-4a20-a7d8-f4d831125755%22%5D "Go to definition"), you should use:

```javascript
import PatientWaiting from './components/PatientWaiting';
```

Here's the corrected 

App.js

 file:

```javascript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Login from './components/Login';
import Register from './components/Register';
import Homepage from './components/Homepage';
import EDNavbar from './components/EDNavbar';
import PatientWaiting from './components/PatientWaiting'; // Ensure the casing matches the file name

function App() {
  return (
    <Router>
      <EDNavbar />
      <div className="container">
        <Routes>
          <Route path="/" element={<Homepage />} />
          <Route path="/login" element={<Login />} />
          <Route path="/register" element={<Register />} />
          <Route path="/patientWaiting" element={<PatientWaiting />} /> {/* Corrected component name */}
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

Make sure that the file name on your file system is exactly [`PatientWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2FApp.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A6%2C%22character%22%3A7%7D%7D%5D%2C%227e5e9e82-6242-4a20-a7d8-f4d831125755%22%5D "Go to definition"). If you are using a case-insensitive file system (like on Windows), you might need to rename the file to something else and then back to [`PatientWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2FApp.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A6%2C%22character%22%3A7%7D%7D%5D%2C%227e5e9e82-6242-4a20-a7d8-f4d831125755%22%5D "Go to definition") to ensure the casing is correct.

liamtannerr: I now want to complete a pull request where I merge my branch with main

GitHub Copilot: To complete a pull request and merge your branch with the main branch, follow these steps:

1. **Commit and push your changes**:
   Make sure all your changes are committed and pushed to your branch.

   ```bash
   git add .
   git commit -m "Add PatientWaiting component with loading spinner"
   git push origin landing-page-waiting-room
   ```

2. **Create a pull request on GitHub**:
   - Go to your repository on GitHub.
   - You should see a prompt to create a pull request for your recently pushed branch. Click on "Compare & pull request".
   - Fill in the details for the pull request, such as the title and description.
   - Make sure the base branch is `main` and the compare branch is `landing-page-waiting-room`.
   - Click on "Create pull request".

3. **Review and merge the pull request**:
   - Once the pull request is created, you or a team member can review the changes.
   - If everything looks good, click on "Merge pull request".
   - Confirm the merge by clicking on "Confirm merge".

4. **Delete the branch (optional)**:
   After the merge, you can delete the branch if it's no longer needed.

   ```bash
   git branch -d landing-page-waiting-room
   git push origin --delete landing-page-waiting-room
   ```

By following these steps, you will successfully merge your branch with the main branch.

liamtannerr: I now want to start on the nurse waiting for triage tickets route. This page will be fairly complex as it will need to pull virtual triage tickets from the database/ queue. I'm not really sure how this will work yet.

GitHub Copilot: To start on the nurse waiting for triage tickets route, you can follow these steps:

1. **Create a new component for the nurse waiting page**.
2. **Set up routing for the new component**.
3. **Fetch data from the backend** (this will require setting up an API endpoint on your backend if it doesn't already exist).
4. **Display the fetched data in your component**.

### Step 1: Create a New Component

Create a new file called `NurseWaiting.js` in the `src/components` directory.

```javascript
// src/components/NurseWaiting.js
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Fetch tickets from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets'); // Adjust the endpoint as needed
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  return (
    <div>
      <h1>Nurse Waiting Room</h1>
      <ul>
        {tickets.map(ticket => (
          <li key={ticket.id}>{ticket.description}</li>
        ))}
      </ul>
    </div>
  );
};

export default NurseWaiting;
```

### Step 2: Set Up Routing

Update your 

App.js

 file to include the new route for the `NurseWaiting` component.

```javascript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Login from './components/Login';
import Register from './components/Register';
import Homepage from './components/Homepage';
import EDNavbar from './components/EDNavbar';
import PatientWaiting from './components/patientWaiting';
import NurseWaiting from './components/NurseWaiting'; // Import the NurseWaiting component

function App() {
  return (
    <Router>
      <EDNavbar />
      <div className="container">
        <Routes>
          <Route path="/" element={<Homepage />} />
          <Route path="/login" element={<Login />} />
          <Route path="/register" element={<Register />} />
          <Route path="/patientWaiting" element={<PatientWaiting />} />
          <Route path="/nurseWaiting" element={<NurseWaiting />} /> {/* Add the new route */}
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

### Step 3: Fetch Data from the Backend

Ensure you have an API endpoint set up on your backend to fetch the triage tickets. This might look something like:

```javascript
// Example using Express.js
app.get('/api/triage-tickets', (req, res) => {
  const tickets = [
    { id: 1, description: 'Patient A needs attention' },
    { id: 2, description: 'Patient B needs attention' },
    // Add more tickets as needed
  ];
  res.json(tickets);
});
```

### Step 4: Display the Fetched Data

The `NurseWaiting` component already includes logic to fetch and display the tickets. You can customize the rendering logic as needed to fit your requirements.

### Preview the New Route

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the new `NurseWaiting` component in action.

liamtannerr: in my nurseWaiting.js file I would like to display the incoming tickets in rectangles With the patient name in bold and the timestamp of when the ticket was created underneath the patient name and smaller. For now, let's just hard code this to get the look right

GitHub Copilot: Sure, let's update your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A40%2C%22character%22%3A15%7D%7D%5D%2C%222f99d674-4dbb-40e3-b8f6-46a4420d60c0%22%5D "Go to definition") file to display the incoming tickets in rectangles with the patient name in bold and the timestamp underneath. We'll hardcode some sample data for now to get the look right.

Here's the updated code:

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Hardcoded sample data
    const sampleTickets = [
      { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM', description: 'Patient A needs attention' },
      { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM', description: 'Patient B needs attention' },
      { id: 3, patientName: 'Alice Johnson', timestamp: '2023-10-01 10:10 AM', description: 'Patient C needs attention' },
    ];
    setTickets(sampleTickets);
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.id} style={{ border: '1px solid #ccc', padding: '10px', borderRadius: '5px', backgroundColor: '#f9f9f9' }}>
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
            <p>{ticket.description}</p>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Hardcoded Sample Data**: We replaced the fetch call with hardcoded sample data to get the look right.
2. **Styling**: Each ticket is displayed in a rectangle with a border, padding, and a light background color. The patient name is in bold, and the timestamp is displayed underneath in a smaller font size.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A40%2C%22character%22%3A15%7D%7D%5D%2C%222f99d674-4dbb-40e3-b8f6-46a4420d60c0%22%5D "Go to definition") component with the hardcoded sample data displayed in rectangles.

liamtannerr: When I hover my cursor over the box, I want it to get slightly larger

GitHub Copilot: To achieve the effect of the box getting slightly larger when you hover over it, you can use CSS for the hover state. You can either add inline styles with JavaScript or use a CSS class.

Here's how you can do it using inline styles with JavaScript:

### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A36%2C%22character%22%3A15%7D%7D%5D%2C%228a2e1d6a-89a1-490c-89d2-01d97e8c37e8%22%5D "Go to definition") with Hover Effect

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Hardcoded sample data
    const sampleTickets = [
      { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM' },
      { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM' },
      { id: 3, patientName: 'Alice Johnson', timestamp: '2023-10-01 10:10 AM' },
    ];
    setTickets(sampleTickets);
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s',
            }}
            onMouseEnter={(e) => e.currentTarget.style.transform = 'scale(1.05)'}
            onMouseLeave={(e) => e.currentTarget.style.transform = 'scale(1)'}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Inline Styles**: Added `transition: 'transform 0.2s'` to the style of each ticket box to enable smooth scaling.
2. **Event Handlers**: Added `onMouseEnter` and `onMouseLeave` event handlers to scale the box up when the mouse enters and scale it back down when the mouse leaves.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A36%2C%22character%22%3A15%7D%7D%5D%2C%228a2e1d6a-89a1-490c-89d2-01d97e8c37e8%22%5D "Go to definition") component with the hover effect.

liamtannerr: How can I increase the gap between the header and the boxes

GitHub Copilot: To increase the gap between the header and the boxes, you can add a margin to the header or the container holding the boxes. Here, we'll add a margin to the header to create the desired spacing.

Here's the updated code:

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Hardcoded sample data
    const sampleTickets = [
      { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM' },
      { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM' },
      { id: 3, patientName: 'Alice Johnson', timestamp: '2023-10-01 10:10 AM'

 },


    ];
    setTickets(sampleTickets);
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1> {/* Added marginBottom */}
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s',
            }}
            onMouseEnter={(e) => e.currentTarget.style.transform = 'scale(1.05)'}
            onMouseLeave={(e) => e.currentTarget.style.transform = 'scale(1)'}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Added `marginBottom` to the header**: The [`h1`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A23%2C%22character%22%3A7%7D%7D%5D%2C%22447d6f3a-426e-416d-9a99-05a8a44b7b1e%22%5D "Go to definition") element now has a `marginBottom` style of [`20px`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A22%2C%22character%22%3A94%7D%7D%5D%2C%22447d6f3a-426e-416d-9a99-05a8a44b7b1e%22%5D "Go to definition") to create space between the header and the boxes.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A36%2C%22character%22%3A15%7D%7D%5D%2C%228a2e1d6a-89a1-490c-89d2-01d97e8c37e8%22%5D "Go to definition") component with the increased gap between the header and the boxes.

liamtannerr: How can I style the boxes in the Nurse Waiting page to have a different background color when hovered over?

GitHub Copilot: To style the boxes in the [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A50%2C%22character%22%3A15%7D%7D%5D%2C%2221fe2c27-2306-464c-b0dd-0f95c2010bec%22%5D "Go to definition") page to have a different background color when hovered over, you can use inline styles with JavaScript event handlers or CSS classes. Here, I'll show you how to do it using inline styles with JavaScript event handlers.

### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A50%2C%22character%22%3A15%7D%7D%5D%2C%2221fe2c27-2306-464c-b0dd-0f95c2010bec%22%5D "Go to definition") with Hover Background Color Change

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Hardcoded sample data
    const sampleTickets = [
      { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM' },
      { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM' },
      { id: 3, patientName: 'Alice Johnson', timestamp: '2023-10-01 10:10 AM' },
    ];
    setTickets(sampleTickets);
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.backgroundColor = '#e0f7fa'; // Change background color on hover
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.backgroundColor = '#f9f9f9'; // Revert background color on mouse leave
            }}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Inline Styles**: Added [`transition: 'transform 0.2s, background-color 0.2s'`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A37%2C%22character%22%3A12%7D%7D%5D%2C%2221fe2c27-2306-464c-b0dd-0f95c2010bec%22%5D "Go to definition") to the style of each ticket box to enable smooth transitions for both scaling and background color changes.
2. **Event Handlers**: Updated the [`onMouseEnter`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A38%2C%22character%22%3A12%7D%7D%5D%2C%2221fe2c27-2306-464c-b0dd-0f95c2010bec%22%5D "Go to definition") and [`onMouseLeave`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A39%2C%22character%22%3A12%7D%7D%5D%2C%2221fe2c27-2306-464c-b0dd-0f95c2010bec%22%5D "Go to definition") event handlers to change the background color when the mouse enters and reverts it when the mouse leaves.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A50%2C%22character%22%3A15%7D%7D%5D%2C%2221fe2c27-2306-464c-b0dd-0f95c2010bec%22%5D "Go to definition") component with the hover background color change.

liamtannerr: I now want to display a page for each triage ticket when I click on its box. For now this page can just display the same information as there is inside the box (name and timestamp)

GitHub Copilot: To display a page for each triage ticket when you click on its box, you can use React Router to navigate to a new route that displays the details of the selected ticket. Here are the steps to achieve this:

1. **Create a new component for the ticket details page**.
2. **Set up routing for the new component**.
3. **Update the `NurseWaiting` component to navigate to the ticket details page when a box is clicked**.

### Step 1: Create a New Component for the Ticket Details Page

Create a new file called `TicketDetails.js` in the `src/components` directory.

```javascript
// src/components/TicketDetails.js
import React from 'react';
import { useParams } from 'react-router-dom';

const TicketDetails = ({ tickets }) => {
  const { id } = useParams();
  const ticket = tickets.find(ticket => ticket.id === parseInt(id));

  if (!ticket) {
    return <div>Ticket not found</div>;
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1>Ticket Details</h1>
      <div style={{ 
        border: '1px solid #ccc',
        padding: '10px',
        borderRadius: '5px',
        backgroundColor: '#f9f9f9',
        width: '80%',
        textAlign: 'center'
      }}>
        <strong>{ticket.patientName}</strong>
        <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
      </div>
    </div>
  );
};

export default TicketDetails;
```

### Step 2: Set Up Routing for the New Component

Update your `App.js` file to include the new route for the `TicketDetails` component.

```javascript
import React, { useState } from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Login from './components/Login';
import Register from './components/Register';
import Homepage from './components/Homepage';
import EDNavbar from './components/EDNavbar';
import PatientWaiting from './components/PatientWaiting';
import NurseWaiting from './components/NurseWaiting';
import TicketDetails from './components/TicketDetails';

function App() {
  const [tickets, setTickets] = useState([
    { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM' },
    { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM' },
    { id: 3, patientName: 'Alice Johnson', timestamp: '2023-10-01 10:10 AM' },
  ]);

  return (
    <Router>
      <EDNavbar />
      <div className="container">
        <Routes>
          <Route path="/" element={<Homepage />} />
          <Route path="/login" element={<Login />} />
          <Route path="/register" element={<Register />} />
          <Route path="/patientWaiting" element={<PatientWaiting />} />
          <Route path="/nurseWaiting" element={<NurseWaiting tickets={tickets} />} />
          <Route path="/ticket/:id" element={<TicketDetails tickets={tickets} />} />
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

### Step 3: Update the `NurseWaiting` Component

Update the `NurseWaiting` component to navigate to the ticket details page when a box is clicked.

```javascript
import React, { useEffect, useState } from 'react';
import { useNavigate } from 'react-router-dom';

const NurseWaiting = ({ tickets }) => {
  const [loading, setLoading] = useState(true);
  const navigate = useNavigate();

  useEffect(() => {
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.backgroundColor = '#e0f7fa';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.backgroundColor = '#f9f9f9';
            }}
            onClick={() => navigate(`/ticket/${ticket.id}`)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **TicketDetails Component**: Created a new component to display the details of a selected ticket.
2. **Routing**: Updated the `App.js` file to include a new route for the `TicketDetails` component.
3. **Navigation**: Updated the `NurseWaiting` component to navigate to the ticket details page when a box is clicked using the `useNavigate` hook from `react-router-dom`.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser. Click on a ticket box to navigate to the ticket details page.

liamtannerr: I don't actually want this to create a whole new route. I want The box to just expand to filll most of the page

GitHub Copilot: To achieve the effect of expanding the box to fill most of the page when clicked, you can use state to track the selected ticket and conditionally render the expanded view. Here's how you can do it:

### Updated `NurseWaiting.js`

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Hardcoded sample data
    const sampleTickets = [
      { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM' },
      { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM' },
      { id: 3, patientName: 'Isaac Northrop', timestamp: '2023-10-01 10:10 AM' },
      { id: 4, patientName: 'Ashley Mcpherson', timestamp: '2023-10-01 10:15 AM

'

 },
      { id: 5, patientName: 'Erich Rueben', timestamp: '2023-10-01 10:20 AM' },
      { id: 6, patientName: 'Ben Towers', timestamp: '2023-10-01 10:25 AM' },
      { id: 7, patientName: 'Abby Baker', timestamp: '2023-10-01 10:30 AM' },
      { id: 8, patientName: 'Taylor Hall', timestamp: '2023-10-01 10:35 AM' },
      { id: 9, patientName: 'Brody Oday', timestamp: '2023-10-01 10:40 AM' },
    ];
    setTickets(sampleTickets);
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{ 
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.backgroundColor = '#e0f7fa';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.backgroundColor = '#f9f9f9';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **State for Selected Ticket**: Added a new state variable `selectedTicket` to track the currently selected ticket.
2. **Conditional Rendering**: If a ticket is selected, render the expanded view with the ticket details. Otherwise, render the list of tickets.
3. **Event Handlers**: Updated the `onClick` event handler to set the `selectedTicket` state when a box is clicked.
4. **Back Button**: Added a "Back" button in the expanded view to reset the `selectedTicket` state and go back to the list view.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser. Click on a ticket box to see it expand and fill most of the page with the ticket details. Use the "Back" button to return to the list view.

liamtannerr: I changed nurseWaiting.js but nothing happens when I click on a box

GitHub Copilot: It looks like the [`onClick`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A42%2C%22character%22%3A24%7D%7D%5D%2C%229d203bb6-10b0-41f0-8da0-89f30da76ac9%22%5D "Go to definition") event handler for setting the selected ticket might be missing or not properly set up. Let's ensure that the [`onClick`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A42%2C%22character%22%3A24%7D%7D%5D%2C%229d203bb6-10b0-41f0-8da0-89f30da76ac9%22%5D "Go to definition") event handler is correctly added to the ticket boxes and that the state is properly managed.

Here's the complete updated 

nurseWaiting.js

 file with the necessary changes:

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Hardcoded sample data
    const sampleTickets = [
      { id: 1, patientName: 'John Doe', timestamp: '2023-10-01 10:00 AM' },
      { id: 2, patientName: 'Jane Smith', timestamp: '2023-10-01 10:05 AM' },
      { id: 3, patientName: 'Alice Johnson', timestamp: '2023-10-01 10:10 AM' },
    ];
    setTickets(sampleTickets);
    setLoading(false);
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{ 
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **State for Selected Ticket**: Added a new state variable [`selectedTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A40%2C%22character%22%3A25%7D%7D%5D%2C%229d203bb6-10b0-41f0-8da0-89f30da76ac9%22%5D "Go to definition") to track the currently selected ticket.
2. **Conditional Rendering**: If a ticket is selected, render the expanded view with the ticket details. Otherwise, render the list of tickets.
3. **Event Handlers**: Added the [`onClick`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A42%2C%22character%22%3A24%7D%7D%5D%2C%229d203bb6-10b0-41f0-8da0-89f30da76ac9%22%5D "Go to definition") event handler to set the [`selectedTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A40%2C%22character%22%3A25%7D%7D%5D%2C%229d203bb6-10b0-41f0-8da0-89f30da76ac9%22%5D "Go to definition") state when a box is clicked.
4. **Back Button**: Added a "Back" button in the expanded view to reset the [`selectedTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A40%2C%22character%22%3A25%7D%7D%5D%2C%229d203bb6-10b0-41f0-8da0-89f30da76ac9%22%5D "Go to definition") state and go back to the list view.

### Preview the Changes

Start your development server:

```bash
npm start
```

Navigate to `http://localhost:3000/nurseWaiting` in your browser. Click on a ticket box to see it expand and fill most of the page with the ticket details. Use the "Back" button to return to the list view.

liamtannerr: I now have a compass database set up with a virtual triage ticket in it. How can I start the process of changing my nurseWaiting.js file so that it it pulls triage tickets from the data base rather than using hard coded tickets like it does now. I assume I will also have to edit the python code in the back end as well?

GitHub Copilot: Yes, you will need to make changes both to your backend (Python code) to create an API endpoint that fetches triage tickets from your database and to your frontend (React code) to call this API and display the tickets.

### Step 1: Set Up the Backend

Assuming you are using Flask for your backend, here is an example of how you can set up an endpoint to fetch triage tickets from a MongoDB database using the `pymongo` library.

#### Install `pymongo`

First, install the `pymongo` library if you haven't already:

```bash
pip install pymongo
```

#### Create the API Endpoint

Update your Flask app to include an endpoint that fetches triage tickets from the MongoDB database.

```python
from flask import Flask, jsonify
from pymongo import MongoClient

app = Flask(__name__)

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

@app.route('/api/triage-tickets', methods=['GET'])
def get_tickets():
    tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
    return jsonify(tickets)

if __name__ == '__main__':
    app.run(debug=True)
```

### Step 2: Update the Frontend

Update your 

nurseWaiting.js

 file to fetch the triage tickets from the backend API.

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{ 
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Backend**:
   - Set up a MongoDB client using `pymongo`.
   - Created an API endpoint `/api/triage-tickets` that fetches triage tickets from the MongoDB collection and returns them as JSON.

2. **Frontend**:
   - Updated the `useEffect` hook to fetch triage tickets from the backend API.
   - Replaced the hardcoded sample data with the fetched data.
   - Handled loading and error states.

### Preview the Changes

1. **Start the Backend**:
   Make sure your Flask app is running:

   ```bash
   python app.py
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A82%2C%22character%22%3A15%7D%7D%5D%2C%227ee58678-80b3-4e66-b90e-7d1725bfb6f7%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

liamtannerr: we're using fast api not flask

GitHub Copilot: Got it. Let's set up the backend using FastAPI to create an endpoint that fetches triage tickets from a MongoDB database. Then, we'll update the frontend to fetch data from this endpoint.

### Step 1: Set Up the Backend with FastAPI

#### Install Dependencies

First, install the necessary dependencies:

```bash
pip install fastapi uvicorn pymongo
```

#### Create the FastAPI App

Create a file called `main.py` for your FastAPI app:

```python
from fastapi import FastAPI
from pymongo import MongoClient
from typing import List, Dict

app = FastAPI()

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

@app.get("/api/triage-tickets", response_model=List[Dict])
def get_tickets():
    tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
    return tickets

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### Step 2: Update the Frontend

Update your 

nurseWaiting.js

 file to fetch the triage tickets from the FastAPI endpoint.

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{ 
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Backend**:
   - Set up a MongoDB client using `pymongo`.
   - Created an API endpoint `/api/triage-tickets` that fetches triage tickets from the MongoDB collection and returns them as JSON using FastAPI.

2. **Frontend**:
   - Updated the `useEffect` hook to fetch triage tickets from the FastAPI endpoint.
   - Replaced the hardcoded sample data with the fetched data.
   - Handled loading and error states.

### Preview the Changes

1. **Start the Backend**:
   Make sure your FastAPI app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A82%2C%22character%22%3A15%7D%7D%5D%2C%2291c6d6e9-f4ef-4c49-8d19-261320127080%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

liamtannerr: liamtanner@w134-87-173-195 app % pip install fastapi uvicorn pymongo
zsh: command not found: pip

GitHub Copilot: It looks like `pip` is not recognized as a command on your system. This could be due to a few reasons, such as Python not being installed or `pip` not being added to your system's PATH.

Here are the steps to resolve this:

### Step 1: Install Python

If Python is not installed, you can install it using Homebrew (a package manager for macOS). If you don't have Homebrew installed, you can install it by following the instructions on [brew.sh](https://brew.sh/).

1. **Install Homebrew** (if not already installed):

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Python**:

   ```bash
   brew install python
   ```

### Step 2: Verify Python and Pip Installation

After installing Python, verify that both Python and `pip` are installed and accessible:

```bash
python3 --version
pip3 --version
```

### Step 3: Install FastAPI, Uvicorn, and PyMongo

Use `pip3` to install the required packages:

```bash
pip3 install fastapi uvicorn pymongo
```

### Step 4: Set Up the FastAPI App

Create a file called `main.py` for your FastAPI app:

```python
from fastapi import FastAPI
from pymongo import MongoClient
from typing import List, Dict

app = FastAPI()

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

@app.get("/api/triage-tickets", response_model=List[Dict])
def get_tickets():
    tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
    return tickets

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### Step 5: Update the Frontend

Update your file:///Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/components/nurseWaiting.js file to fetch the triage tickets from the FastAPI endpoint.

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{ 
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Backend**:
   - Set up a MongoDB client using `pymongo`.
   - Created an API endpoint `/api/triage-tickets` that fetches triage tickets from the MongoDB collection and returns them as JSON using FastAPI.

2. **Frontend**:
   - Updated the `useEffect` hook to fetch triage tickets from the FastAPI endpoint.
   - Replaced the hardcoded sample data with the fetched data.
   - Handled loading and error states.

### Preview the Changes

1. **Start the Backend**:
   Make sure your FastAPI app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A82%2C%22character%22%3A15%7D%7D%5D%2C%2291c6d6e9-f4ef-4c49-8d19-261320127080%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

liamtannerr: We already have a main.py at TEAM-14/app/mr_back/main.py

GitHub Copilot: Great, since you already have a 

main.py

 file for your FastAPI application, you can add the new endpoint for fetching triage tickets from MongoDB to this existing file.

### Step 1: Update 

main.py



Add the necessary imports and the new endpoint to your existing 

main.py

 file:

```python
from fastapi import FastAPI
from pymongo import MongoClient
from typing import List, Dict
from api.auth_routes import router as auth_router

app = FastAPI()

# Include existing auth routes
app.include_router(auth_router, prefix="/auth")

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}

@app.get("/api/triage-tickets", response_model=List[Dict])
def get_tickets():
    tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
    return tickets
```

### Step 2: Update the Frontend

Update your file:///Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/src/components/nurseWaiting.js file to fetch the triage tickets from the FastAPI endpoint.

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{ 
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div
            key={ticket.id}
            style={{
              border: '1px solid #ccc',
              padding: '10px',
              borderRadius: '5px',
              backgroundColor: '#f9f9f9',
              transition: 'transform 0.2s, background-color 0.2s',
              cursor: 'pointer'
            }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Backend**:
   - Added the necessary imports for `pymongo` and `typing`.
   - Set up a MongoDB client using `pymongo`.
   - Created an API endpoint `/api/triage-tickets` that fetches triage tickets from the MongoDB collection and returns them as JSON using FastAPI.

2. **Frontend**:
   - Updated the `useEffect` hook to fetch triage tickets from the FastAPI endpoint.
   - Replaced the hardcoded sample data with the fetched data.
   - Handled loading and error states.

### Preview the Changes

1. **Start the Backend**:
   Make sure your FastAPI app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A82%2C%22character%22%3A15%7D%7D%5D%2C%2291c6d6e9-f4ef-4c49-8d19-261320127080%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

liamtannerr: @terminal I want to merge my branch to main

GitHub Copilot: ```sh
git checkout main && git merge {branch_name}
```

- `{branch_name}`: The name of the branch you want to merge into `main`.

liamtannerr: explain the auth_routes.py file to me and show me how I can apply this knowledge to creating triage_routes.py which is responsible for handling the triage data

GitHub Copilot: Sure, let's start by explaining the `auth_routes.py` file. Typically, an `auth_routes.py` file in a FastAPI application would handle user authentication-related routes, such as login, registration, and token verification.

### Example `auth_routes.py`

```python
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel
from typing import Optional

router = APIRouter()

# Dummy user database
fake_users_db = {
    "johndoe": {
        "username": "johndoe",
        "full_name": "John Doe",
        "email": "johndoe@example.com",
        "hashed_password": "fakehashedsecret",
        "disabled": False,
    }
}

class User(BaseModel):
    username: str
    email: Optional[str] = None
    full_name: Optional[str] = None
    disabled: Optional[bool] = None

class UserInDB(User):
    hashed_password: str

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

def fake_hash_password(password: str):
    return "fakehashed" + password

def get_user(db, username: str):
    if username in db:
        user_dict = db[username]
        return UserInDB(**user_dict)

def fake_decode_token(token):
    # This doesn't provide any security at all
    # Check the next version
    user = get_user(fake_users_db, token)
    return user

async def get_current_user(token: str = Depends(oauth2_scheme)):
    user = fake_decode_token(token)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return user

async def get_current_active_user(current_user: User = Depends(get_current_user)):
    if current_user.disabled:
        raise HTTPException(status_code=400, detail="Inactive user")
    return current_user

@router.post("/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user_dict = fake_users_db.get(form_data.username)
    if not user_dict:
        raise HTTPException(status_code=400, detail="Incorrect username or password")
    user = UserInDB(**user_dict)
    hashed_password = fake_hash_password(form_data.password)
    if not hashed_password == user.hashed_password:
        raise HTTPException(status_code=400, detail="Incorrect username or password")

    return {"access_token": user.username, "token_type": "bearer"}

@router.get("/users/me", response_model=User)
async def read_users_me(current_user: User = Depends(get_current_active_user)):
    return current_user
```

### Explanation

1. **Router Setup**: An [`APIRouter`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A20%7D%7D%5D%2C%2270984030-3787-4abc-b279-8e96860d11e2%22%5D "Go to definition") instance is created to handle authentication routes.
2. **Dummy Database**: A fake user database is used for demonstration purposes.
3. **Models**: Pydantic models (`User` and `UserInDB`) are defined to represent user data.
4. **OAuth2 Scheme**: `OAuth2PasswordBearer` is used to handle OAuth2 password flow.
5. **Utility Functions**: Functions to hash passwords, get users from the database, and decode tokens are defined.
6. **Dependency Functions**: Functions to get the current user and check if the user is active are defined.
7. **Routes**: Routes for login (`/token`) and getting the current user (`/users/me`) are defined.

### Creating 

triage_routes.py



Now, let's create 

triage_routes.py

 to handle triage data. This file will include routes to get, create, update, and delete triage tickets.

#### Step 1: Define the Router and Models

Create a new file called 

triage_routes.py

:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from pydantic import BaseModel
from typing import List, Optional
from pymongo import MongoClient

router = APIRouter()

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

class TriageTicket(BaseModel):
    id: Optional[str]
    patientName: str
    timestamp: str
    description: Optional[str] = None

# Dependency to get the current user (assuming you have a similar function in auth_routes)
from auth_routes import get_current_active_user

#### Step 2: Define the Routes

```python
@router.get("/triage-tickets", response_model=List[TriageTicket])
async def get_tickets():
    tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
    return tickets

@router.post("/triage-tickets", response_model=TriageTicket)
async def create_ticket(ticket: TriageTicket, current_user: User = Depends(get_current_active_user)):
    ticket_dict = ticket.dict()
    tickets_collection.insert_one(ticket_dict)
    return ticket

@router.put("/triage-tickets/{ticket_id}", response_model=TriageTicket)
async def update_ticket(ticket_id: str, ticket: TriageTicket, current_user: User = Depends(get_current_active_user)):
    result = tickets_collection.update_one({"id": ticket_id}, {"$set": ticket.dict()})
    if result.matched_count == 0:
        raise HTTPException(status_code=404, detail="Ticket not found")
    return ticket

@router.delete("/triage-tickets/{ticket_id}", response_model=dict)
async def delete_ticket(ticket_id: str, current_user: User = Depends(get_current_active_user)):
    result = tickets_collection.delete_one({"id": ticket_id})
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="Ticket not found")
    return {"message": "Ticket deleted successfully"}
```

#### Step 3: Include the Router in `main.py`

Update your file:///Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/main.py file to include the new `triage_routes` router:

```python
from fastapi import FastAPI
from pymongo import MongoClient
from typing import List, Dict
from api.auth_routes import router as auth_router
from api.triage_routes import router as triage_router

app = FastAPI()

# Include existing auth routes
app.include_router(auth_router, prefix="/auth")
app.include_router(triage_router, prefix="/api")

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Explanation

1. **Router Setup**: An `APIRouter` instance is created to handle triage routes.
2. **MongoDB Client**: A MongoDB client is set up to interact with the `triage_tickets` collection.
3. **Models**: A Pydantic model (`TriageTicket`) is defined to represent triage ticket data.
4. **Routes**: Routes to get, create, update, and delete triage tickets are defined.
5. **Dependencies**: The `get_current_active_user` dependency is used to ensure that only authenticated users can create, update, or delete tickets.

### Preview the Changes

1. **Start the Backend**:
   Make sure your Fast

API

 app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated `NurseWaiting` component fetching and displaying triage tickets from the database.### Explanation

1. **Router Setup**: An `APIRouter` instance is created to handle triage routes.
2. **MongoDB Client**: A MongoDB client is set up to interact with the `triage_tickets` collection.
3. **Models**: A Pydantic model (`TriageTicket`) is defined to represent triage ticket data.
4. **Routes**: Routes to get, create, update, and delete triage tickets are defined.
5. **Dependencies**: The `get_current_active_user` dependency is used to ensure that only authenticated users can create, update, or delete tickets.

### Preview the Changes

1. **Start the Backend**:
   Make sure your Fast app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated `NurseWaiting` component fetching and displaying triage tickets from the database.

liamtannerr: This is the auth_routes.py file that I am talking about

GitHub Copilot: Thank you for providing the 

auth_routes.py

 file. Based on this file, we can create a similar structure for handling triage data in a new `triage_routes.py` file.

### Step 1: Create `triage_routes.py`

Create a new file called `triage_routes.py` in the `api` directory.

### Step 2: Define the Router and Models

Define the necessary imports, models, and router setup in `triage_routes.py`.

```python
from fastapi import APIRouter, Depends, HTTPException, status
from pydantic import BaseModel
from typing import List, Optional
from pymongo import MongoClient
from services.auth_service import get_current_active_user  # Assuming this function exists in auth_service

router = APIRouter()

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

class TriageTicket(BaseModel):
    id: Optional[str]
    patientName: str
    timestamp: str
    description: Optional[str] = None
```

### Step 3: Define the Routes

Add the routes to handle triage data.

```python
@router.get("/triage-tickets", response_model=List[TriageTicket])
async def get_tickets():
    tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
    return tickets

@router.post("/triage-tickets", response_model=TriageTicket)
async def create_ticket(ticket: TriageTicket, current_user: UserResponse = Depends(get_current_active_user)):
    ticket_dict = ticket.dict()
    tickets_collection.insert_one(ticket_dict)
    return ticket

@router.put("/triage-tickets/{ticket_id}", response_model=TriageTicket)
async def update_ticket(ticket_id: str, ticket: TriageTicket, current_user: UserResponse = Depends(get_current_active_user)):
    result = tickets_collection.update_one({"id": ticket_id}, {"$set": ticket.dict()})
    if result.matched_count == 0:
        raise HTTPException(status_code=404, detail="Ticket not found")
    return ticket

@router.delete("/triage-tickets/{ticket_id}", response_model=dict)
async def delete_ticket(ticket_id: str, current_user: UserResponse = Depends(get_current_active_user)):
    result = tickets_collection.delete_one({"id": ticket_id})
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="Ticket not found")
    return {"message": "Ticket deleted successfully"}
```

### Step 4: Include the Router in `main.py`

Update your `main.py` file to include the new `triage_routes` router.

```python
from fastapi import FastAPI
from pymongo import MongoClient
from api.auth_routes import router as auth_router
from api.triage_routes import router as triage_router

app = FastAPI()

# Include existing auth routes
app.include_router(auth_router, prefix="/auth")
app.include_router(triage_router, prefix="/api")

# Set up MongoDB client
client = MongoClient('mongodb://localhost:27017/')
db = client['your_database_name']
tickets_collection = db['triage_tickets']

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Explanation

1. **Router Setup**: An [`APIRouter`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Fauth_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A20%7D%7D%5D%2C%22263c4198-d20b-4efd-9922-e94be808f40d%22%5D "Go to definition") instance is created to handle triage routes.
2. **MongoDB Client**: A MongoDB client is set up to interact with the `triage_tickets` collection.
3. **Models**: A Pydantic model (`TriageTicket`) is defined to represent triage ticket data.
4. **Routes**: Routes to get, create, update, and delete triage tickets are defined.
5. **Dependencies**: The `get_current_active_user` dependency is used to ensure that only authenticated users can create, update, or delete tickets.

### Preview the Changes

1. **Start the Backend**:
   Make sure your FastAPI app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated `NurseWaiting` component fetching and displaying triage tickets from the database.

liamtannerr: Let's just start with a detailed explanation of the auth_routes.py file

GitHub Copilot: Sure, let's go through the `auth_routes.py` file in detail.

### `auth_routes.py` File

```python
from fastapi import APIRouter, Depends
from models.User import PatientRegister, PatientLogin, UserResponse
from services.auth_service import register_service, login_service, get_user_service
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

router = APIRouter()
security = HTTPBearer()

@router.post("/register", response_model=UserResponse)
async def register(user: PatientRegister):
    return await register_service(user)

@router.post("/login", response_model=UserResponse)
async def login(user: PatientLogin):
    return await login_service(user)

@router.get("/user", response_model=UserResponse)
async def get_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    return await get_user_service(credentials.credentials)
```

### Explanation

1. **Imports**:
   - [`APIRouter`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A20%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition") and [`Depends`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A31%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition") from [`fastapi`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A5%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition"): Used to create a router and handle dependencies.
   - `PatientRegister`, `PatientLogin`, `UserResponse` from [`models.User`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A5%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition"): These are Pydantic models that define the structure of the data for registration, login, and user response.
   - `register_service`, `login_service`, `get_user_service` from `services.auth_service`: These are service functions that handle the business logic for registration, login, and fetching user details.
   - `HTTPBearer` and `HTTPAuthorizationCredentials` from [`fastapi.security`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A5%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition"): Used to handle HTTP Bearer authentication.

2. **Router Setup**:
   - `router = APIRouter()`: Creates a new router instance to handle authentication-related routes.
   - `security = HTTPBearer()`: Sets up HTTP Bearer authentication.

3. **Register Route**:
   - `@router.post("/register", response_model=UserResponse)`: Defines a POST endpoint at `/register` that returns a `UserResponse` model.
   - `async def register(user: PatientRegister)`: The function takes a `PatientRegister` model as input.
   - `return await register_service(user)`: Calls the `register_service` function to handle the registration logic and returns the result.

4. **Login Route**:
   - `@router.post("/login", response_model=UserResponse)`: Defines a POST endpoint at `/login` that returns a `UserResponse` model.
   - `async def login(user: PatientLogin)`: The function takes a `PatientLogin` model as input.
   - `return await login_service(user)`: Calls the `login_service` function to handle the login logic and returns the result.

5. **Get User Route**:
   - `@router.get("/user", response_model=UserResponse)`: Defines a GET endpoint at `/user` that returns a `UserResponse` model.
   - `async def get_user(credentials: HTTPAuthorizationCredentials = Depends(security))`: The function takes `HTTPAuthorizationCredentials` as input, which is provided by the `security` dependency.
   - `return await get_user_service(credentials.credentials)`: Calls the `get_user_service` function to fetch the user details based on the provided credentials and returns the result.

### Models

The models used in this file are defined in [`models.User`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A5%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition"). Here is an example of what these models might look like:

```python
from pydantic import BaseModel
from typing import Optional

class PatientRegister(BaseModel):
    username: str
    password: str
    email: str

class PatientLogin(BaseModel):
    username: str
    password: str

class UserResponse(BaseModel):
    id: str
    username: str
    email: str
    token: Optional[str] = None
```

### Services

The service functions used in this file are defined in `services.auth_service`. Here is an example of what these functions might look like:

```python
from models.User import PatientRegister, PatientLogin, UserResponse
from fastapi import HTTPException, status

async def register_service(user: PatientRegister) -> UserResponse:
    # Logic to register the user
    # For example, save the user to the database and return a UserResponse
    pass

async def login_service(user: PatientLogin) -> UserResponse:
    # Logic to authenticate the user
    # For example, verify the username and password and return a UserResponse with a token
    pass

async def get_user_service(token: str) -> UserResponse:
    # Logic to get the user details based on the token
    # For example, decode the token and fetch the user from the database
    pass
```

### Summary

- **Router**: The [`APIRouter`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A20%7D%7D%5D%2C%225c4078f7-563e-4280-8798-68df936f8fc6%22%5D "Go to definition") instance is used to define routes related to authentication.
- **Models**: Pydantic models are used to define the structure of the data for registration, login, and user response.
- **Services**: Service functions handle the business logic for registration, login, and fetching user details.
- **Authentication**: HTTP Bearer authentication is used to secure the routes.

This structure allows for a clean separation of concerns, with the router handling the HTTP requests, the models defining the data structure, and the services handling the business logic.

liamtannerr: What is the ultimate goal of this file

GitHub Copilot: The ultimate goal of the 

auth_service.py

 file is to handle the business logic related to user authentication for your FastAPI application. This includes functions for logging in users, registering new users, and potentially other authentication-related tasks such as token generation and validation.

### Key Responsibilities

1. **Database Connection**:
   - Connects to a MongoDB database using the [`pymongo`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A5%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") library.
   - Defines the [`users_collection`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") to interact with the [`users`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A24%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") collection in the MongoDB database.

2. **Token Management**:
   - Uses the [`jwt`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A7%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") library to generate and manage JSON Web Tokens (JWT) for user authentication.
   - Defines a secret key ([`SECRET_KEY`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A13%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")) used to sign the JWTs.

3. **Authentication Services**:
   - Implements the [`login_service`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A10%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") function to authenticate users based on their email and password.
   - Generates a JWT token for authenticated users and includes it in the response.

### Detailed Explanation of the Provided Code

#### Imports

```python
from pymongo import MongoClient
import jwt
from fastapi import HTTPException, status
from models.User import PatientLogin, PatientRegister
from fastapi.security import HTTPBearer
```

- **[`pymongo`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A5%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Used to connect to and interact with the MongoDB database.
- **[`jwt`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A7%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Used to generate and decode JSON Web Tokens (JWT) for authentication.
- **[`fastapi`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A5%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Provides HTTP exceptions and status codes.
- **[`models.User`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A5%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Imports the [`PatientLogin`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A24%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") and [`PatientRegister`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A24%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") Pydantic models.
- **[`fastapi.security`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A5%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Provides HTTP Bearer authentication.

#### Database Connection

```python
uri = 'mongodb+srv://admin:admin@mrcluster.lrupm.mongodb.net/?retryWrites=true&w=majority&tlsAllowInvalidCertificates=true'
client = MongoClient(uri)
db = client['mr_data']
users_collection = db['users']
```

- **[`uri`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A8%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: The connection string for the MongoDB database.
- **[`client`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A9%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Creates a MongoDB client using the connection string.
- **[`db`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A10%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Selects the [`mr_data`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A10%2C%22character%22%3A14%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") database.
- **[`users_collection`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Selects the [`users`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A24%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") collection within the [`mr_data`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A10%2C%22character%22%3A14%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") database.

#### Secret Key and Security

```python


SECRET

_KEY = 'super_secret_key'
security = HTTPBearer()
```

- **[`SECRET_KEY`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A13%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: A secret key used to sign JWT tokens.
- **[`security`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A5%2C%22character%22%3A13%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Sets up HTTP Bearer authentication.

#### Login Service

```python
async def login_service(patientLogin: PatientLogin):
    try:
        patient_data = users_collection.find_one({'email': patientLogin.email, 'password': patientLogin.password})
        
        if patient_data:
            token = generate_token(patientLogin.email)
            patient_data['_id'] = str(patient_data['_id'])  # Convert ObjectId to string
            patient_data['token'] = token
            return patient_data
        
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid email or password")
    
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))
```

- **[`login_service`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A10%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: An asynchronous function that handles user login.
  - **[`patientLogin`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A25%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: A [`PatientLogin`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A24%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") model instance containing the user's email and password.
  - **[`users_collection.find_one`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A0%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Queries the [`users`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A24%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition") collection to find a user with the provided email and password.
  - **[`generate_token`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A22%2C%22character%22%3A20%7D%7D%5D%2C%22e987334b-8bd1-45f9-bf34-7f9af2778e06%22%5D "Go to definition")**: Generates a JWT token for the authenticated user.
  - **`patient_data['_id'] = str(patient_data['_id'])`**: Converts the MongoDB ObjectId to a string.
  - **`patient_data['token'] = token`**: Adds the generated token to the user data.
  - **`return patient_data`**: Returns the user data with the token.
  - **`raise HTTPException`**: Raises an HTTP 401 Unauthorized exception if the email or password is invalid.
  - **`except Exception as e`**: Catches any exceptions and raises an HTTP 500 Internal Server Error exception.

### Summary

The 

auth_service.py

 file is responsible for handling the core authentication logic for your FastAPI application. It connects to a MongoDB database, verifies user credentials, generates JWT tokens, and returns user data with the token. This file ensures that only authenticated users can access certain parts of your application by providing the necessary authentication services.

liamtannerr: give me the purpose of both the auth_service.py file and the auth_routes.py files and compare how they are different.

GitHub Copilot: ### Purpose of 

auth_service.py



The 

auth_service.py

 file is responsible for handling the core business logic related to user authentication. This includes:

1. **Database Interaction**: Connecting to the MongoDB database and interacting with the [`users`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A11%2C%22character%22%3A24%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition") collection.
2. **User Authentication**: Verifying user credentials during login.
3. **User Registration**: Registering new users and ensuring no duplicate users exist.
4. **Token Management**: Generating and decoding JSON Web Tokens (JWT) for user authentication.
5. **Error Handling**: Raising appropriate HTTP exceptions for various error conditions.

### Purpose of 

auth_routes.py



The 

auth_routes.py

 file is responsible for defining the API endpoints related to user authentication. This includes:

1. **Router Setup**: Creating an [`APIRouter`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Fauth_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A20%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition") instance to handle authentication-related routes.
2. **Endpoints**:
   - **Register**: Endpoint for user registration.
   - **Login**: Endpoint for user login.
   - **Get User**: Endpoint for fetching user details based on the provided token.
3. **Dependency Injection**: Using FastAPI's dependency injection system to handle authentication and authorization.

### Comparison: How They Are Different

1. **Responsibilities**:
   - **

auth_service.py

**: Focuses on the business logic and core functionality of authentication, such as interacting with the database, verifying credentials, generating tokens, and handling errors.
   - **

auth_routes.py

**: Focuses on defining the API endpoints that expose the authentication functionality to clients. It uses the services defined in 

auth_service.py

 to perform the actual work.

2. **Functionality**:
   - **

auth_service.py

**: Contains functions that perform the actual authentication tasks, such as [`login_service`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Fauth_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A52%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A10%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition"), [`register_service`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Fauth_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A34%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A33%2C%22character%22%3A10%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition"), [`get_user_service`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Fauth_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A67%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A49%2C%22character%22%3A10%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition"), and [`generate_token`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A22%2C%22character%22%3A20%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition").
   - **

auth_routes.py

**: Contains route definitions that map HTTP requests to the corresponding service functions. For example, the `/login` route calls the [`login_service`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Fauth_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A52%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Fauth_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A10%7D%7D%5D%2C%22505f448f-5e06-43a3-8722-b793d90510c0%22%5D "Go to definition") function.

3. **Interaction**:
   - **

auth_service.py

**: Does not directly handle HTTP requests or responses. Instead, it provides functions that can be called by other parts of the application, such as the routes defined in 

auth_routes.py

.
   - **

auth_routes.py

**: Directly handles HTTP requests and responses. It uses the functions defined in 

auth_service.py

 to perform the necessary authentication tasks and return the appropriate responses to clients.

### Summary

- **

auth_service.py

**: Handles the core business logic for authentication, including database interactions, user verification, token management, and error handling.
- **

auth_routes.py

**: Defines the API endpoints for authentication, mapping HTTP requests to the corresponding service functions in 

auth_service.py

.

By separating the business logic (

auth_service.py

) from the API endpoint definitions (

auth_routes.py

), the codebase is more modular, maintainable, and easier to test.

liamtannerr: now how can I create a triage_routes.py and triage_service.py

GitHub Copilot: To create `triage_routes.py` and `triage_service.py`, we will follow a similar structure to the `auth_routes.py` and `auth_service.py` files. The `triage_routes.py` file will define the API endpoints for handling triage tickets, while the `triage_service.py` file will contain the business logic for managing these tickets.

### Step 1: Create `triage_service.py`

Create a new file called `triage_service.py` in the `services` directory.

#### `triage_service.py`

```python
from pymongo import MongoClient
from fastapi import HTTPException, status
from models.VirtualTriage import VTTicket
from typing import List

# MongoDB connection
uri = 'mongodb+srv://admin:admin@mrcluster.lrupm.mongodb.net/?retryWrites=true&w=majority&tlsAllowInvalidCertificates=true'
client = MongoClient(uri)
db = client['mr_data']
tickets_collection = db['triage_tickets']

async def get_tickets() -> List[VTTicket]:
    try:
        tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
        return tickets
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))

async def create_ticket(ticket: VTTicket) -> VTTicket:
    try:
        ticket_dict = ticket.dict()
        tickets_collection.insert_one(ticket_dict)
        return ticket
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))

async def update_ticket(ticket_id: int, ticket: VTTicket) -> VTTicket:
    try:
        result = tickets_collection.update_one({"

ticket

ID": ticket_id}, {"$set": ticket.dict()})
        if result.matched_count == 0:
            raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Ticket not found")
        return ticket
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))

async def delete_ticket(ticket_id: int) -> dict:
    try:
        result = tickets_collection.delete_one({"ticketID": ticket_id})
        if result.deleted_count == 0:
            raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Ticket not found")
        return {"message": "Ticket deleted successfully"}
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))
```

### Step 2: Create `triage_routes.py`

Create a new file called `triage_routes.py` in the `api` directory.

#### `triage_routes.py`

```python
from fastapi import APIRouter, Depends
from models.VirtualTriage import VTTicket
from services.triage_service import get_tickets, create_ticket, update_ticket, delete_ticket
from typing import List

router = APIRouter()

@router.get("/triage-tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()

@router.post("/triage-tickets", response_model=VTTicket)
async def create_new_ticket(ticket: VTTicket):
    return await create_ticket(ticket)

@router.put("/triage-tickets/{ticket_id}", response_model=VTTicket)
async def update_existing_ticket(ticket_id: int, ticket: VTTicket):
    return await update_ticket(ticket_id, ticket)

@router.delete("/triage-tickets/{ticket_id}", response_model=dict)
async def delete_existing_ticket(ticket_id: int):
    return await delete_ticket(ticket_id)
```

### Step 3: Include the Router in `main.py`

Update your `main.py` file to include the new `triage_routes` router.

#### `main.py`

```python
from fastapi import FastAPI
from pymongo import MongoClient
from api.auth_routes import router as auth_router
from api.triage_routes import router as triage_router

app = FastAPI()

# Include existing auth routes
app.include_router(auth_router, prefix="/auth")
app.include_router(triage_router, prefix="/api")

# Set up MongoDB client
uri = 'mongodb+srv://admin:admin@mrcluster.lrupm.mongodb.net/?retryWrites=true&w=majority&tlsAllowInvalidCertificates=true'
client = MongoClient(uri)
db = client['mr_data']
tickets_collection = db['triage_tickets']

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Explanation

1. **`triage_service.py`**:
   - **Database Connection**: Connects to the MongoDB database and selects the `triage_tickets` collection.
   - **Functions**:
     - `get_tickets()`: Fetches all triage tickets from the database.
     - `create_ticket(ticket: VTTicket)`: Creates a new triage ticket in the database.
     - `update_ticket(ticket_id: int, ticket: VTTicket)`: Updates an existing triage ticket in the database.
     - `delete_ticket(ticket_id: int)`: Deletes a triage ticket from the database.

2. **`triage_routes.py`**:
   - **Router Setup**: Creates an `APIRouter` instance to handle triage-related routes.
   - **Endpoints**:
     - `get_all_tickets()`: GET endpoint to fetch all triage tickets.
     - `create_new_ticket(ticket: VTTicket)`: POST endpoint to create a new triage ticket.
     - `update_existing_ticket(ticket_id: int, ticket: VTTicket)`: PUT endpoint to update an existing triage ticket.
     - `delete_existing_ticket(ticket_id: int)`: DELETE endpoint to delete a triage ticket.

3. **`main.py`**:
   - **Router Inclusion**: Includes the `triage_routes` router in the FastAPI application.

### Summary

By following these steps, you have created a modular structure for handling triage tickets in your FastAPI application. The `triage_service.py` file contains the business logic for managing triage tickets, while the `triage_routes.py` file defines the API endpoints that expose this functionality to clients. The `main.py` file includes the new router, making the endpoints available in your application.

liamtannerr: Now that this is done. I would like to get triage information from the database from my nurseWaiting.js file

GitHub Copilot: To fetch triage information from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") file, you need to update the [`useEffect`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A16%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") hook to call the backend API endpoint that retrieves the triage tickets. This involves making an HTTP GET request to the endpoint you defined in `triage_routes.py`.

### Step 1: Ensure Backend is Running

Make sure your FastAPI backend is running and the endpoint `/api/triage-tickets` is accessible.

### Step 2: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition")

Update the [`useEffect`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A16%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") hook in [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") to fetch the triage tickets from the backend API.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.patientName}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.id} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)'
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)'
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)'
              e.currentTarget.style.boxShadow = 'none'
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.patientName}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Fetch Tickets from Backend**:
   - The [`useEffect`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A16%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") hook now includes an asynchronous function `fetchTickets` that makes an HTTP GET request to the backend API endpoint `http://localhost:8000/api/triage-tickets`.
   - The response is parsed as JSON and the tickets are stored in the [`tickets`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A9%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") state using [`setTickets`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A18%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition").
   - The [`loading`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A9%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") state is set to [`false`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A21%2C%22character%22%3A15%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") once the data is fetched or if an error occurs.

2. **Error Handling**:
   - If an error occurs during the fetch operation, it is logged to the console and the [`loading`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A9%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") state is set to [`false`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A21%2C%22character%22%3A15%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition").

3. **Conditional Rendering**:
   - If [`loading`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A9%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") is [`true`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A41%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition"), a loading message is displayed.
   - If a [`selectedTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A5%2C%22character%22%3A9%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") is set, the ticket details are displayed.
   - Otherwise, the list of tickets is displayed.

### Preview the Changes

1. **Start the Backend**:
   Make sure your FastAPI app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2289e0dec8-dc3e-4e35-829a-23da0cb1825d%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

liamtannerr: i want to merge my working branch <nurse_backend> with the main branch

GitHub Copilot: To merge your working branch `<nurse_backend>` with the main branch, follow these steps:

### Step 1: Commit Your Changes

Make sure all your changes are committed in the `<nurse_backend>` branch.

```bash
git add .
git commit -m "Your commit message"
```

### Step 2: Switch to the Main Branch

Switch to the main branch.

```bash
git checkout main
```

### Step 3: Pull the Latest Changes

Pull the latest changes from the remote main branch to ensure your local main branch is up to date.

```bash
git pull origin main
```

### Step 4: Merge the Working Branch

Merge the `<nurse_backend>` branch into the main branch.

```bash
git merge nurse_backend
```

### Step 5: Resolve Conflicts (if any)

If there are any merge conflicts, resolve them manually. After resolving conflicts, add the resolved files to the staging area and commit the changes.

```bash
git add .
git commit -m "Resolved merge conflicts"
```

### Step 6: Push the Changes

Push the merged changes to the remote main branch.

```bash
git push origin main
```

### Summary of Commands

```bash
git add .
git commit -m "Your commit message"
git checkout main
git pull origin main
git merge nurse_backend
# Resolve conflicts if any
git add .
git commit -m "Resolved merge conflicts"
git push origin main
```

By following these steps, you will successfully merge your `<nurse_backend>` branch with the main branch.

liamtannerr: I have made some changes to my VirtualTriage.py file so that it takes data from my database rather than hardcoded data but now no tickets show up

GitHub Copilot: To troubleshoot why no tickets are showing up after making changes to your 

VirtualTriage.py

 file to fetch data from the database, let's go through a few steps:

1. **Verify Database Connection**: Ensure that your database connection is correctly set up and that you can fetch data from the database.

2. **Check Data in Database**: Verify that the data in your database matches the structure expected by your [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A64%2C%22character%22%3A6%7D%7D%5D%2C%224d1c9eb5-f165-4892-b4b7-8557d90557df%22%5D "Go to definition") model.

3. **Update Backend Service**: Ensure that your backend service correctly fetches and returns the data from the database.

4. **Update Frontend**: Ensure that your frontend correctly fetches and displays the data.

### Step 1: Verify Database Connection

Ensure that your database connection is correctly set up in your backend service.

### Step 2: Check Data in Database

Verify that the data in your database matches the structure expected by your [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A64%2C%22character%22%3A6%7D%7D%5D%2C%224d1c9eb5-f165-4892-b4b7-8557d90557df%22%5D "Go to definition") model. For 

liamtannerr: I meant my nursewaiting.js file

GitHub Copilot: Got it. Let's ensure that your `NurseWaiting.js` file correctly fetches and displays the triage tickets from the database. Here are the steps to troubleshoot and fix the issue:

1. **Verify Backend Endpoint**: Ensure that the backend endpoint `/api/triage-tickets` is correctly set up and returning the expected data.
2. **Update Frontend**: Ensure that the frontend correctly fetches and displays the data.

### Step 1: Verify Backend Endpoint

Ensure that your backend endpoint `/api/triage-tickets` is correctly set up and returning the expected data. You can test this using a tool like Postman or cURL.

Example cURL command:

```bash
curl -X GET http://localhost:8000/api/triage-tickets
```

Ensure that the response contains the expected data structure.

### Step 2: Update Frontend

Update your `NurseWaiting.js` file to correctly fetch and display the data.

#### Updated `NurseWaiting.js`

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
        setLoading(false);
      } catch (error) {
        console.error('Error fetching tickets:', error);
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>{selectedTicket.userID}</strong>
          <div style={{ fontSize: '0.8em', color: '#555' }}>{selectedTicket.timestamp}</div>
          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)'
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)'
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)'
              e.currentTarget.style.boxShadow = 'none'
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>{ticket.userID}</strong>
            <div style={{ fontSize: '0.8em', color: '#555' }}>{ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Fetch Tickets from Backend**:
   - The `useEffect` hook includes an asynchronous function `fetchTickets` that makes an HTTP GET request to the backend API endpoint `http://localhost:8000/api/triage-tickets`.
   - The response is parsed as JSON and the tickets are stored in the `tickets` state using `setTickets`.
   - The `loading` state is set to `false` once the data is fetched or if an error occurs.

2. **Error Handling**:
   - If an error occurs during the fetch operation, it is logged to the console and the `loading` state is set to `false`.

3. **Conditional Rendering**:
   - If `loading` is `true`, a loading message is displayed.
   - If a `selectedTicket` is set, the ticket details are displayed.
   - Otherwise, the list of tickets is displayed.

### Preview the Changes

1. **Start the Backend**:
   Make sure your FastAPI app is running:

   ```bash
   uvicorn main:app --reload
   ```

2. **Start the Frontend**:
   Start your React development server:

   ```bash
   npm start
   ```

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated `NurseWaiting` component fetching and displaying triage tickets from the database.

liamtannerr: Attached are all the files relevant to the issue. Where can I start?

GitHub Copilot: To troubleshoot and resolve the issue where no tickets are showing up in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") file, let's go through the following steps:

1. **Verify Backend Endpoint**: Ensure that the backend endpoint `/api/triage-tickets` is correctly set up and returning the expected data.
2. **Check Data in Database**: Verify that the data in your database matches the structure expected by your [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A33%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A64%2C%22character%22%3A6%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Ftriage_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A33%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") model.
3. **Update Frontend**: Ensure that the frontend correctly fetches and displays the data.

### Step 1: Verify Backend Endpoint

Ensure that your backend endpoint `/api/triage-tickets` is correctly set up and returning the expected data. You can test this using a tool like Postman or cURL.

Example cURL command:

```bash
curl -X GET http://localhost:8000/api/triage-tickets
```

Ensure that the response contains the expected data structure.

### Step 2: Check Data in Database

Verify that the data in your database matches the structure expected by your [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A33%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A64%2C%22character%22%3A6%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Ftriage_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A33%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") model. For example, ensure that each ticket document in the [`VTTickets`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Ftriage_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A9%2C%22character%22%3A25%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") collection has fields like [`ticketID`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A65%2C%22character%22%3A4%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Ftriage_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A28%2C%22character%22%3A49%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition"), [`userID`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A66%2C%22character%22%3A4%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A41%2C%22character%22%3A52%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition"), [`timestamp`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A81%2C%22character%22%3A4%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A42%2C%22character%22%3A59%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition"), etc.

### Step 3: Update Frontend

Update your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") file to correctly fetch and display the data.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Explanation

1. **Fetch Tickets from Backend**:
   - The [`useEffect`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A0%2C%22character%22%3A16%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") hook includes an asynchronous function [`fetchTickets`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A9%2C%22character%22%3A10%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") that makes an HTTP GET request to the backend API endpoint `http://localhost:8000/api/triage-tickets`.
   - The response is parsed as JSON and the tickets are stored in the [`tickets`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Ftriage_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A13%2C%22character%22%3A8%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A9%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A7%2C%22character%22%3A21%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") state using [`setTickets`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A18%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition").
   - The [`loading`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A9%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") state is set to [`false`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A19%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") once the data is fetched or if an error occurs.

2. **Error Handling**:
   - If an error occurs during the fetch operation, it is logged to the console and the [`loading`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A9%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") state is set to [`false`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A17%2C%22character%22%3A19%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition").

3. **Conditional Rendering**:
   - If [`loading`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A9%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") is [`true`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fservices%2Ftriage_service.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A6%2C%22character%22%3A74%7D%7D%2C%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A4%2C%22character%22%3A41%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition"), a loading message is displayed.
   - If a [`selectedTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A5%2C%22character%22%3A9%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") is set, the ticket details are displayed.
   - Otherwise, the list of tickets is displayed.

### Summary

By following these steps, you should be able to fetch and display triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22931596a2-4110-4cfe-a3ff-f970d4140952%22%5D "Go to definition") file. Ensure that your backend endpoint is correctly set up and returning the expected data, and that your frontend correctly fetches and displays the data.

liamtannerr: liamtanner@Liams-Air mr_ed % curl -X GET http://localhost:8000/api/triage-tickets
curl: (7) Failed to connect to localhost port 8000 after 0 ms: Couldn't connect to server

GitHub Copilot: The error message indicates that the cURL command failed to connect to the server at `localhost:8000`. This could be due to a few reasons:

1. **Backend Server is Not Running**: Ensure that your FastAPI server is running.
2. **Incorrect Port**: Verify that the FastAPI server is running on port 8000.
3. **Network Issues**: Ensure there are no network issues preventing the connection.

### Step 1: Ensure Backend Server is Running

Make sure your FastAPI server is running. You can start the server using the following command:

```bash
uvicorn main:app --reload
```

### Step 2: Verify the Port

Ensure that the FastAPI server is running on port 8000. By default, `uvicorn` runs on port 8000, but you can specify a different port if needed:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Step 3: Check the Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined in your FastAPI application.

### Step 4: Test the Endpoint Again

After starting the FastAPI server, test the endpoint again using cURL:

```bash
curl -X GET http://localhost:8000/api/triage-tickets
```

### Step 5: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22c1036bdc-96fe-4a92-9143-e677ae287cba%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22c1036bdc-96fe-4a92-9143-e677ae287cba%22%5D "Go to definition") file matches the backend route:

```javascript
const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to start your FastAPI server and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22c1036bdc-96fe-4a92-9143-e677ae287cba%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: liamtanner@Liams-Air mr_ed % uvicorn main:app --reload                                                    
zsh: command not found: uvicorn

GitHub Copilot: It looks like `uvicorn` is not installed or not available in your PATH. Let's go through the steps to install `uvicorn` and run your FastAPI application.

### Step 1: Install Uvicorn

If you don't have `uvicorn` installed, you can install it using `pip`. If you are using a virtual environment, make sure it is activated.

```bash
pip install uvicorn
```

### Step 2: Run the FastAPI Application

Once `uvicorn` is installed, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 3: Verify the Backend Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 4: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to install `uvicorn`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: liamtanner@Liams-Air mr_ed % pip install uvicorn
zsh: command not found: pip

GitHub Copilot: It looks like `pip` is not recognized as a command on your system. This could be due to a few reasons, such as Python not being installed or `pip` not being added to your system's PATH.

Here are the steps to resolve this:

### Step 1: Install Python

If Python is not installed, you can install it using Homebrew (a package manager for macOS). If you don't have Homebrew installed, you can install it by following the instructions on [brew.sh](https://brew.sh/).

1. **Install Homebrew** (if not already installed):

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Python**:

   ```bash
   brew install python
   ```

### Step 2: Verify Python and Pip Installation

After installing Python, verify that both Python and `pip` are installed and accessible:

```bash
python3 --version
pip3 --version
```

### Step 3: Install Uvicorn

Use `pip3` to install `uvicorn`:

```bash
pip3 install uvicorn
```

### Step 4: Run the FastAPI Application

Once `uvicorn` is installed, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 5: Verify the Backend Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 6: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://localhost:8000/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to install `uvicorn`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ee865d99-7648-4487-8bf2-32ca20fc4123%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: liamtanner@Liams-Air mr_ed % pip3 install uvicorn

[notice] A new release of pip is available: 24.2 -> 24.3.1
[notice] To update, run: python3.13 -m pip install --upgrade pip
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try brew install
    xyz, where xyz is the package you are trying to
    install.
    
    If you wish to install a Python library that isn't in Homebrew,
    use a virtual environment:
    
    python3 -m venv path/to/venv
    source path/to/venv/bin/activate
    python3 -m pip install xyz
    
    If you wish to install a Python application that isn't in Homebrew,
    it may be easiest to use 'pipx install xyz', which will manage a
    virtual environment for you. You can install pipx with
    
    brew install pipx
    
    You may restore the old behavior of pip by passing
    the '--break-system-packages' flag to pip, or by adding
    'break-system-packages = true' to your pip.conf file. The latter
    will permanently disable this error.
    
    If you disable this error, we STRONGLY recommend that you additionally
    pass the '--user' flag to pip, or set 'user = true' in your pip.conf
    file. Failure to do this can result in a broken Homebrew installation.
    
    Read more about this behavior here: <https://peps.python.org/pep-0668/>

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.

GitHub Copilot: It looks like you're encountering an issue with installing packages in a system-managed Python environment. To resolve this, you can use a virtual environment to manage your Python packages. This is a recommended practice as it isolates your project dependencies from the system Python installation.

### Step 1: Create a Virtual Environment

1. **Create a virtual environment**:

   ```bash
   python3 -m venv venv
   ```

2. **Activate the virtual environment**:

   ```bash
   source venv/bin/activate
   ```

### Step 2: Install Uvicorn in the Virtual Environment

Once the virtual environment is activated, you can install `uvicorn`:

```bash
pip install uvicorn
```

### Step 3: Run the FastAPI Application

With `uvicorn` installed in the virtual environment, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 4: Verify the Backend Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 5: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to create a virtual environment, install `uvicorn`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: (venv) liamtanner@Liams-Air mr_back % uvicorn main:app --reload
INFO:     Will watch for changes in these directories: ['/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [6198] using StatReload
Process SpawnProcess-1:
Traceback (most recent call last):
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/multiprocessing/process.py", line 313, in _bootstrap
    self.run()
    ~~~~~~~~^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/multiprocessing/process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/_subprocess.py", line 80, in subprocess_started
    target(sockets=sockets)
    ~~~~~~^^^^^^^^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/server.py", line 65, in run
    return asyncio.run(self.serve(sockets=sockets))
           ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/asyncio/runners.py", line 194, in run
    return runner.run(main)
           ~~~~~~~~~~^^^^^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/asyncio/runners.py", line 118, in run
    return self._loop.run_until_complete(task)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/asyncio/base_events.py", line 721, in run_until_complete
    return future.result()
           ~~~~~~~~~~~~~^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/server.py", line 69, in serve
    await self._serve(sockets)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/server.py", line 76, in _serve
    config.load()
    ~~~~~~~~~~~^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/config.py", line 434, in load
    self.loaded_app = import_from_string(self.app)
                      ~~~~~~~~~~~~~~~~~~^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/importer.py", line 22, in import_from_string
    raise exc from None
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_ed/venv/lib/python3.13/site-packages/uvicorn/importer.py", line 19, in import_from_string
    module = importlib.import_module(module_str)
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1022, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/main.py", line 1, in <module>
    from fastapi import FastAPI
ModuleNotFoundError: No module named 'fastapi'


GitHub Copilot: The error message indicates that the `fastapi` module is not found. This is likely because it is not installed in your virtual environment. Let's go through the steps to install `fastapi` and ensure your virtual environment is set up correctly.

### Step 1: Activate the Virtual Environment

Make sure your virtual environment is activated. If it is not already activated, you can activate it using the following command:

```bash
source venv/bin/activate
```

### Step 2: Install FastAPI and Uvicorn

With the virtual environment activated, install `fastapi` and `uvicorn`:

```bash
pip install fastapi uvicorn
```

### Step 3: Verify the Installation

Ensure that `fastapi` and `uvicorn` are installed correctly:

```bash
pip show fastapi
pip show uvicorn
```

### Step 4: Run the FastAPI Application

Once `fastapi` and `uvicorn` are installed, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 5: Verify the Backend Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 6: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to install `fastapi` and `uvicorn`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: (venv) liamtanner@Liams-Air mr_back % source venv/bin/activate
source: no such file or directory: venv/bin/activate

GitHub Copilot: It looks like the virtual environment might not be set up correctly or you might be in the wrong directory. Let's go through the steps to ensure the virtual environment is created and activated correctly.

### Step 1: Create a Virtual Environment

1. **Navigate to your project directory**:

   ```bash
   cd /Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back
   ```

2. **Create a virtual environment**:

   ```bash
   python3 -m venv venv
   ```

### Step 2: Activate the Virtual Environment

Once the virtual environment is created, activate it:

```bash
source venv/bin/activate
```

### Step 3: Install FastAPI and Uvicorn

With the virtual environment activated, install `fastapi` and `uvicorn`:

```bash
pip install fastapi uvicorn
```

### Step 4: Run the FastAPI Application

With `fastapi` and `uvicorn` installed, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 5: Verify the Backend Endpoint

Ensure that the endpoint `/api/tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 6: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to create a virtual environment, install `fastapi` and `uvicorn`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: (venv) liamtanner@Liams-Air mr_back % cd /Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back    
(venv) liamtanner@Liams-Air mr_back % python3 -m venv venv
(venv) liamtanner@Liams-Air mr_back % source venv/bin/activate
(venv) liamtanner@Liams-Air mr_back % pip install fastapi uvicorn
Collecting fastapi
  Downloading fastapi-0.115.4-py3-none-any.whl.metadata (27 kB)
Collecting uvicorn
  Using cached uvicorn-0.32.0-py3-none-any.whl.metadata (6.6 kB)
Collecting starlette<0.42.0,>=0.40.0 (from fastapi)
  Downloading starlette-0.41.2-py3-none-any.whl.metadata (6.0 kB)
Collecting pydantic!=1.8,!=1.8.1,!=2.0.0,!=2.0.1,!=2.1.0,<3.0.0,>=1.7.4 (from fastapi)
  Downloading pydantic-2.9.2-py3-none-any.whl.metadata (149 kB)
Collecting typing-extensions>=4.8.0 (from fastapi)
  Downloading typing_extensions-4.12.2-py3-none-any.whl.metadata (3.0 kB)
Collecting click>=7.0 (from uvicorn)
  Using cached click-8.1.7-py3-none-any.whl.metadata (3.0 kB)
Collecting h11>=0.8 (from uvicorn)
  Using cached h11-0.14.0-py3-none-any.whl.metadata (8.2 kB)
Collecting annotated-types>=0.6.0 (from pydantic!=1.8,!=1.8.1,!=2.0.0,!=2.0.1,!=2.1.0,<3.0.0,>=1.7.4->fastapi)
  Downloading annotated_types-0.7.0-py3-none-any.whl.metadata (15 kB)
Collecting pydantic-core==2.23.4 (from pydantic!=1.8,!=1.8.1,!=2.0.0,!=2.0.1,!=2.1.0,<3.0.0,>=1.7.4->fastapi)
  Downloading pydantic_core-2.23.4-cp313-cp313-macosx_11_0_arm64.whl.metadata (6.6 kB)
Collecting anyio<5,>=3.4.0 (from starlette<0.42.0,>=0.40.0->fastapi)
  Downloading anyio-4.6.2.post1-py3-none-any.whl.metadata (4.7 kB)
Collecting idna>=2.8 (from anyio<5,>=3.4.0->starlette<0.42.0,>=0.40.0->fastapi)
  Downloading idna-3.10-py3-none-any.whl.metadata (10 kB)
Collecting sniffio>=1.1 (from anyio<5,>=3.4.0->starlette<0.42.0,>=0.40.0->fastapi)
  Downloading sniffio-1.3.1-py3-none-any.whl.metadata (3.9 kB)
Downloading fastapi-0.115.4-py3-none-any.whl (94 kB)
Using cached uvicorn-0.32.0-py3-none-any.whl (63 kB)
Using cached click-8.1.7-py3-none-any.whl (97 kB)
Using cached h11-0.14.0-py3-none-any.whl (58 kB)
Downloading pydantic-2.9.2-py3-none-any.whl (434 kB)
Downloading pydantic_core-2.23.4-cp313-cp313-macosx_11_0_arm64.whl (1.8 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.8/1.8 MB 435.6 kB/s eta 0:00:00
Downloading starlette-0.41.2-py3-none-any.whl (73 kB)
Downloading typing_extensions-4.12.2-py3-none-any.whl (37 kB)
Downloading annotated_types-0.7.0-py3-none-any.whl (13 kB)
Downloading anyio-4.6.2.post1-py3-none-any.whl (90 kB)
Downloading idna-3.10-py3-none-any.whl (70 kB)
Downloading sniffio-1.3.1-py3-none-any.whl (10 kB)
Installing collected packages: typing-extensions, sniffio, idna, h11, click, annotated-types, uvicorn, pydantic-core, anyio, starlette, pydantic, fastapi
Successfully installed annotated-types-0.7.0 anyio-4.6.2.post1 click-8.1.7 fastapi-0.115.4 h11-0.14.0 idna-3.10 pydantic-2.9.2 pydantic-core-2.23.4 sniffio-1.3.1 starlette-0.41.2 typing-extensions-4.12.2 uvicorn-0.32.0

[notice] A new release of pip is available: 24.2 -> 24.3.1
[notice] To update, run: pip install --upgrade pip
(venv) liamtanner@Liams-Air mr_back % uvicorn main:app --reload
INFO:     Will watch for changes in these directories: ['/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [6450] using StatReload
Process SpawnProcess-1:
Traceback (most recent call last):
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/multiprocessing/process.py", line 313, in _bootstrap
    self.run()
    ~~~~~~~~^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/multiprocessing/process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/_subprocess.py", line 80, in subprocess_started
    target(sockets=sockets)
    ~~~~~~^^^^^^^^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/server.py", line 65, in run
    return asyncio.run(self.serve(sockets=sockets))
           ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/asyncio/runners.py", line 194, in run
    return runner.run(main)
           ~~~~~~~~~~^^^^^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/asyncio/runners.py", line 118, in run
    return self._loop.run_until_complete(task)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/asyncio/base_events.py", line 721, in run_until_complete
    return future.result()
           ~~~~~~~~~~~~~^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/server.py", line 69, in serve
    await self._serve(sockets)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/server.py", line 76, in _serve
    config.load()
    ~~~~~~~~~~~^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/config.py", line 434, in load
    self.loaded_app = import_from_string(self.app)
                      ~~~~~~~~~~~~~~~~~~^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/importer.py", line 22, in import_from_string
    raise exc from None
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/importer.py", line 19, in import_from_string
    module = importlib.import_module(module_str)
  File "/opt/homebrew/Cellar/python@3.13/3.13.0_1/Frameworks/Python.framework/Versions/3.13/lib/python3.13/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1022, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/main.py", line 2, in <module>
    from api.auth_routes import router as auth_router
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/api/auth_routes.py", line 3, in <module>
    from services.auth_service import register_service, login_service, get_user_service
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/services/auth_service.py", line 1, in <module>
    from pymongo import MongoClient
ModuleNotFoundError: No module named 'pymongo'

GitHub Copilot: It looks like the `pymongo` package is not installed in your virtual environment. Let's install `pymongo` and ensure all necessary packages are installed.

### Step 1: Install `pymongo`

With your virtual environment activated, install `pymongo`:

```bash
pip install pymongo
```

### Step 2: Verify Installation

Ensure that `pymongo` is installed correctly:

```bash
pip show pymongo
```

### Step 3: Run the FastAPI Application

Once `pymongo` is installed, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 4: Verify the Backend Endpoint

Ensure that the endpoint `/api/tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 5: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to install `pymongo`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1022, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/main.py", line 2, in <module>
    from api.auth_routes import router as auth_router
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/api/auth_routes.py", line 3, in <module>
    from services.auth_service import register_service, login_service, get_user_service
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/services/auth_service.py", line 2, in <module>
    import jwt
ModuleNotFoundError: No module named 'jwt'


GitHub Copilot: It looks like the `jwt` module is not installed in your virtual environment. Let's install `PyJWT`, which is the library used for handling JSON Web Tokens (JWT) in Python.

### Step 1: Install `PyJWT`

With your virtual environment activated, install `PyJWT`:

```bash
pip install PyJWT
```

### Step 2: Verify Installation

Ensure that `PyJWT` is installed correctly:

```bash
pip show PyJWT
```

### Step 3: Run the FastAPI Application

Once `PyJWT` is installed, you can run your FastAPI application. Make sure you are in the directory where your `main.py` file is located.

```bash
uvicorn main:app --reload
```

### Step 4: Verify the Backend Endpoint

Ensure that the endpoint `/api/tickets` is correctly defined in your FastAPI application and that it is returning the expected data.

### Step 5: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22b0541d0c-e2b1-4179-a140-ed075a80a723%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to install `PyJWT`, start your FastAPI server, and fetch triage tickets from the database in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D "Go to definition") file. Ensure that your backend server is running, the endpoint is correctly defined, and the fetch URL in your frontend matches the backend route.

liamtannerr: (venv) liamtanner@Liams-Air mr_back % uvicorn main:app --reload                 

INFO:     Will watch for changes in these directories: ['/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [6629] using StatReload
INFO:     Started server process [6631]
INFO:     Waiting for application startup.
INFO:     Application startup complete.


GitHub Copilot: Great! Your FastAPI server is running successfully. Now, let's ensure that your frontend is correctly fetching data from the backend.

### Step 1: Verify Backend Endpoint

First, let's verify that the backend endpoint `/api/tickets` is working correctly. You can use a tool like Postman or cURL to test the endpoint.

Example cURL command:

```bash
curl -X GET http://127.0.0.1:8000/api/tickets
```

Ensure that the response contains the expected data structure.

### Step 2: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition")

Ensure that your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition") file is correctly set up to fetch data from the backend.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://127.0.0.1:8000/api/tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Step 3: Start the Frontend

Ensure your React development server is running:

```bash
npm start
```

### Step 4: Verify the Frontend

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

### Summary

By following these steps, you should be able to verify that your backend endpoint is working correctly and ensure that your frontend is correctly fetching and displaying data from the backend.

liamtannerr: liamtanner@w134-87-173-070 Team-14 % curl -X GET http://127.0.0.1:8000/api/tickets
{"detail":"Not Found"}%          

GitHub Copilot: The `{"detail":"Not Found"}` response indicates that the endpoint `/api/tickets` is not defined in your FastAPI application. Let's ensure that the endpoint is correctly defined in your FastAPI application.

### Step 1: Define the Endpoint in `triage_routes.py`

Ensure that the endpoint `/api/tickets` is correctly defined in your `triage_routes.py` file.

#### `triage_routes.py`

```python
from fastapi import APIRouter, Depends
from models.VirtualTriage import VTTicket
from services.triage_service import get_tickets, create_ticket, update_ticket, delete_ticket
from typing import List

router = APIRouter()

@router.get("/tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()

@router.post("/tickets", response_model=VTTicket)
async def create_new_ticket(ticket: VTTicket):
    return await create_ticket(ticket)

@router.put("/tickets/{ticket_id}", response_model=VTTicket)
async def update_existing_ticket(ticket_id: int, ticket: VTTicket):
    return await update_ticket(ticket_id, ticket)

@router.delete("/tickets/{ticket_id}", response_model=dict)
async def delete_existing_ticket(ticket_id: int):
    return await delete_ticket(ticket_id)
```

### Step 2: Include the Router in `main.py`

Ensure that the `triage_routes` router is included in your `main.py` file.

#### `main.py`

```python
from fastapi import FastAPI
from api.auth_routes import router as auth_router
from api.triage_routes import router as triage_router

app = FastAPI()

# Include existing auth routes
app.include_router(auth_router, prefix="/auth")
app.include_router(triage_router, prefix="/api")

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Step 3: Verify the Backend Endpoint

Ensure that the endpoint `/api/tickets` is correctly defined and accessible. Restart your FastAPI server if necessary:

```bash
uvicorn main:app --reload
```

### Step 4: Test the Endpoint Again

Test the endpoint again using cURL:

```bash
curl -X GET http://127.0.0.1:8000/api/tickets
```

### Step 5: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22205c6243-b057-4783-aae9-fe44aa453750%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22205c6243-b057-4783-aae9-fe44aa453750%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22205c6243-b057-4783-aae9-fe44aa453750%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://127.0.0.1:8000/api/tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to define the `/api/tickets` endpoint in your FastAPI application, include the router in your `main.py` file, and ensure that your frontend is correctly fetching and displaying data from the backend.

liamtannerr: I edited nurseWaiting.js to fetch from '/api/triage-tickets' so that it matches triage_routes.py

GitHub Copilot: Great! Now that you've updated 

nurseWaiting.js

 to fetch from `/api/triage-tickets`, let's ensure that the backend endpoint is correctly defined and that the frontend is correctly fetching and displaying the data.

### Step 1: Verify Backend Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined in your `triage_routes.py` file.

#### `triage_routes.py`

```python
from fastapi import APIRouter, Depends
from models.VirtualTriage import VTTicket
from services.triage_service import get_tickets, create_ticket, update_ticket, delete_ticket
from typing import List

router = APIRouter()

@router.get("/triage-tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()

@router.post("/triage-tickets", response_model=VTTicket)
async def create_new_ticket(ticket: VTTicket):
    return await create_ticket(ticket)

@router.put("/triage-tickets/{ticket_id}", response_model=VTTicket)
async def update_existing_ticket(ticket_id: int, ticket: VTTicket):
    return await update_ticket(ticket_id, ticket)

@router.delete("/triage-tickets/{ticket_id}", response_model=dict)
async def delete_existing_ticket(ticket_id: int):
    return await delete_ticket(ticket_id)
```

### Step 2: Include the Router in `main.py`

Ensure that the `triage_routes` router is included in your `main.py` file.

#### `main.py`

```python
from fastapi import FastAPI
from api.auth_routes import router as auth_router
from api.triage_routes import router as triage_router

app = FastAPI()

# Include existing auth routes
app.include_router(auth_router, prefix="/auth")
app.include_router(triage_router, prefix="/api")

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Step 3: Verify the Backend Endpoint

Ensure that the endpoint `/api/triage-tickets` is correctly defined and accessible. Restart your FastAPI server if necessary:

```bash
uvicorn main:app --reload
```

### Step 4: Test the Endpoint Again

Test the endpoint again using cURL:

```bash
curl -X GET http://127.0.0.1:8000/api/triage-tickets
```

### Step 5: Update [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition")

Ensure that the fetch URL in your [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition") file matches the backend route.

#### Updated [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22f5c65740-039b-48e4-a672-ba854ba11a1c%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to define the `/api/triage-tickets` endpoint in your FastAPI application, include the router in your `main.py` file, and ensure that your frontend is correctly fetching and displaying data from the backend.

liamtannerr: why is the prefix api and not triage?

GitHub Copilot: The prefix [`api`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A5%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition") is typically used to indicate that the routes are part of the application's API. However, if you want to use [`triage`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A21%2C%22character%22%3A44%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition") as the prefix for the triage-related routes, you can do so. 

Let's update the 

main.py

 file to use the [`api`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A5%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition") prefix for the authentication routes and the [`triage`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A21%2C%22character%22%3A44%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition") prefix for the triage routes.

### Updated 

main.py



```python
from fastapi import FastAPI
from api.auth_routes import router as auth_router
from fastapi.middleware.cors import CORSMiddleware
from api.triage_routes import router as triage_router

app = FastAPI()

origins = [
    "http://localhost",
    "http://localhost:3000"
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth_router, prefix="/api")
app.include_router(triage_router, prefix="/triage")

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Updated [`triage_routes.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A9%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition")

Ensure that the routes in [`triage_routes.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A9%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition") are correctly defined.

#### [`triage_routes.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmain.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A3%2C%22character%22%3A9%7D%7D%5D%2C%225f94e666-77dd-4c6a-b4e2-6d44abce9e57%22%5D "Go to definition")

```python
from fastapi import APIRouter, Depends
from models.VirtualTriage import VTTicket
from services.triage_service import get_tickets, create_ticket, update_ticket, delete_ticket
from typing import List

router = APIRouter()

@router.get("/tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()

@router.post("/tickets", response_model=VTTicket)
async def create_new_ticket(ticket: VTTicket):
    return await create_ticket(ticket)

@router.put("/tickets/{ticket_id}", response_model=VTTicket)
async def update_existing_ticket(ticket_id: int, ticket: VTTicket):
    return await update_ticket(ticket_id, ticket)

@router.delete("/tickets/{ticket_id}", response_model=dict)
async def delete_existing_ticket(ticket_id: int):
    return await delete_ticket(ticket_id)
```

### Updated `NurseWaiting.js`

Ensure that the fetch URL in your `NurseWaiting.js` file matches the updated backend route.

#### `NurseWaiting.js`

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('http://127.0.0.1:8000/triage/tickets');  // Ensure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID || 'N/A'}
            <div style={{ fontSize: '0.8em', color: '#555' }}><strong>Timestamp:</strong> {ticket.timestamp}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Summary

By following these steps, you should be able to define the `/triage/tickets` endpoint in your FastAPI application, include the router in your 

main.py

 file, and ensure that your frontend is correctly fetching and displaying data from the backend.

liamtannerr: I am now getting a respone in my terminal where I ran "uvicorn main:app --reload" When I run "curl -X GET http://127.0.0.1:8000/api/triage-tickets" in another terminal. But it doesn't seem entirely correct. As the output of  the terminal where I ran the curl command is: "Internal Server Error% ". I will paste the output from the terminal where I ran the uvicorn command in the next message

GitHub Copilot: Sure, please provide the output from the terminal where you ran the `uvicorn` command. This will help diagnose the issue causing the "Internal Server Error".

liamtannerr: (venv) liamtanner@Liams-Air mr_back % uvicorn main:app --reload                 

INFO:     Will watch for changes in these directories: ['/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [6629] using StatReload
INFO:     Started server process [6631]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     127.0.0.1:61271 - "GET /api/tickets HTTP/1.1" 404 Not Found
WARNING:  StatReload detected changes in 'main.py'. Reloading...
INFO:     Shutting down
INFO:     Waiting for application shutdown.
INFO:     Application shutdown complete.
INFO:     Finished server process [6631]
INFO:     Started server process [7221]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     127.0.0.1:62915 - "GET /api/tickets HTTP/1.1" 404 Not Found
WARNING:  StatReload detected changes in 'main.py'. Reloading...
INFO:     Shutting down
INFO:     Waiting for application shutdown.
INFO:     Application shutdown complete.
INFO:     Finished server process [7221]
INFO:     Started server process [7294]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     127.0.0.1:62965 - "GET /api/tickets HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:62978 - "GET /api/tickets HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:62980 - "GET /api/tickets HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:62994 - "GET /api/triage-tickets HTTP/1.1" 500 Internal Server Error
ERROR:    Exception in ASGI application
Traceback (most recent call last):
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/protocols/http/h11_impl.py", line 406, in run_asgi
    result = await app(  # type: ignore[func-returns-value]
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        self.scope, self.receive, self.send
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    )
    ^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/uvicorn/middleware/proxy_headers.py", line 60, in __call__
    return await self.app(scope, receive, send)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/fastapi/applications.py", line 1054, in __call__
    await super().__call__(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/applications.py", line 113, in __call__
    await self.middleware_stack(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/middleware/errors.py", line 187, in __call__
    raise exc
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/middleware/errors.py", line 165, in __call__
    await self.app(scope, receive, _send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/middleware/cors.py", line 85, in __call__
    await self.app(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/middleware/exceptions.py", line 62, in __call__
    await wrap_app_handling_exceptions(self.app, conn)(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/_exception_handler.py", line 53, in wrapped_app
    raise exc
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/_exception_handler.py", line 42, in wrapped_app
    await app(scope, receive, sender)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/routing.py", line 715, in __call__
    await self.middleware_stack(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/routing.py", line 735, in app
    await route.handle(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/routing.py", line 288, in handle
    await self.app(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/routing.py", line 76, in app
    await wrap_app_handling_exceptions(app, request)(scope, receive, send)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/_exception_handler.py", line 53, in wrapped_app
    raise exc
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/_exception_handler.py", line 42, in wrapped_app
    await app(scope, receive, sender)
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/starlette/routing.py", line 73, in app
    response = await f(request)
               ^^^^^^^^^^^^^^^^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/fastapi/routing.py", line 327, in app
    content = await serialize_response(
              ^^^^^^^^^^^^^^^^^^^^^^^^^
    ...<9 lines>...
    )
    ^
  File "/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back/venv/lib/python3.13/site-packages/fastapi/routing.py", line 176, in serialize_response
    raise ResponseValidationError(
        errors=_normalize_errors(errors), body=response_content
    )
fastapi.exceptions.ResponseValidationError: 18 validation errors:
  {'type': 'missing', 'loc': ('response', 0, 'ticketID'), 'msg': 'Field required', 'input': {'userID': 'user12345', 'ED': 'Hospital A - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T13:59:00Z', 'generalSymptoms': {'fever': True, 'chills': True, 'fatigue': False, 'weakness': True, 'weightChange': False, 'nightSweats': False}, 'respiratorySymptoms': {'cough': False, 'shortnessOfBreath': True, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': True, 'chestPain': False}, 'gastrointestinalSymptoms': {'nausea': False, 'vomiting': False, 'diarrhea': True, 'constipation': False, 'abdominalPain': False, 'appetiteLoss': True}, 'neurologicalSymptoms': {'headache': True, 'dizziness': False, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': True, 'musclePain': False, 'stiffness': False, 'backPain': True}, 'cardiovascularSymptoms': {'palpitations': False, 'swellinglegsAnkles': True, 'chestPain': False, 'acceleratedHeartbeat': True}, 'skinSymptoms': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}, 'allergies': ['peanuts', 'shellfish'], 'medications': ['ibuprofen'], 'duration': '3 days'}}
  {'type': 'int_parsing', 'loc': ('response', 0, 'userID'), 'msg': 'Input should be a valid integer, unable to parse string as an integer', 'input': 'user12345'}
  {'type': 'missing', 'loc': ('response', 0, 'durationOfSymptoms'), 'msg': 'Field required', 'input': {'userID': 'user12345', 'ED': 'Hospital A - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T13:59:00Z', 'generalSymptoms': {'fever': True, 'chills': True, 'fatigue': False, 'weakness': True, 'weightChange': False, 'nightSweats': False}, 'respiratorySymptoms': {'cough': False, 'shortnessOfBreath': True, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': True, 'chestPain': False}, 'gastrointestinalSymptoms': {'nausea': False, 'vomiting': False, 'diarrhea': True, 'constipation': False, 'abdominalPain': False, 'appetiteLoss': True}, 'neurologicalSymptoms': {'headache': True, 'dizziness': False, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': True, 'musclePain': False, 'stiffness': False, 'backPain': True}, 'cardiovascularSymptoms': {'palpitations': False, 'swellinglegsAnkles': True, 'chestPain': False, 'acceleratedHeartbeat': True}, 'skinSymptoms': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}, 'allergies': ['peanuts', 'shellfish'], 'medications': ['ibuprofen'], 'duration': '3 days'}}
  {'type': 'missing', 'loc': ('response', 0, 'listAllergies'), 'msg': 'Field required', 'input': {'userID': 'user12345', 'ED': 'Hospital A - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T13:59:00Z', 'generalSymptoms': {'fever': True, 'chills': True, 'fatigue': False, 'weakness': True, 'weightChange': False, 'nightSweats': False}, 'respiratorySymptoms': {'cough': False, 'shortnessOfBreath': True, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': True, 'chestPain': False}, 'gastrointestinalSymptoms': {'nausea': False, 'vomiting': False, 'diarrhea': True, 'constipation': False, 'abdominalPain': False, 'appetiteLoss': True}, 'neurologicalSymptoms': {'headache': True, 'dizziness': False, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': True, 'musclePain': False, 'stiffness': False, 'backPain': True}, 'cardiovascularSymptoms': {'palpitations': False, 'swellinglegsAnkles': True, 'chestPain': False, 'acceleratedHeartbeat': True}, 'skinSymptoms': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}, 'allergies': ['peanuts', 'shellfish'], 'medications': ['ibuprofen'], 'duration': '3 days'}}
  {'type': 'missing', 'loc': ('response', 0, 'pastMedicalConditions'), 'msg': 'Field required', 'input': {'userID': 'user12345', 'ED': 'Hospital A - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T13:59:00Z', 'generalSymptoms': {'fever': True, 'chills': True, 'fatigue': False, 'weakness': True, 'weightChange': False, 'nightSweats': False}, 'respiratorySymptoms': {'cough': False, 'shortnessOfBreath': True, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': True, 'chestPain': False}, 'gastrointestinalSymptoms': {'nausea': False, 'vomiting': False, 'diarrhea': True, 'constipation': False, 'abdominalPain': False, 'appetiteLoss': True}, 'neurologicalSymptoms': {'headache': True, 'dizziness': False, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': True, 'musclePain': False, 'stiffness': False, 'backPain': True}, 'cardiovascularSymptoms': {'palpitations': False, 'swellinglegsAnkles': True, 'chestPain': False, 'acceleratedHeartbeat': True}, 'skinSymptoms': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}, 'allergies': ['peanuts', 'shellfish'], 'medications': ['ibuprofen'], 'duration': '3 days'}}
  {'type': 'missing', 'loc': ('response', 0, 'skinSymptoms', 'bruising'), 'msg': 'Field required', 'input': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}}
  {'type': 'missing', 'loc': ('response', 0, 'skinSymptoms', 'wounds'), 'msg': 'Field required', 'input': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}}
  {'type': 'missing', 'loc': ('response', 0, 'psychologicalSymptoms'), 'msg': 'Field required', 'input': {'userID': 'user12345', 'ED': 'Hospital A - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T13:59:00Z', 'generalSymptoms': {'fever': True, 'chills': True, 'fatigue': False, 'weakness': True, 'weightChange': False, 'nightSweats': False}, 'respiratorySymptoms': {'cough': False, 'shortnessOfBreath': True, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': True, 'chestPain': False}, 'gastrointestinalSymptoms': {'nausea': False, 'vomiting': False, 'diarrhea': True, 'constipation': False, 'abdominalPain': False, 'appetiteLoss': True}, 'neurologicalSymptoms': {'headache': True, 'dizziness': False, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': True, 'musclePain': False, 'stiffness': False, 'backPain': True}, 'cardiovascularSymptoms': {'palpitations': False, 'swellinglegsAnkles': True, 'chestPain': False, 'acceleratedHeartbeat': True}, 'skinSymptoms': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}, 'allergies': ['peanuts', 'shellfish'], 'medications': ['ibuprofen'], 'duration': '3 days'}}
  {'type': 'missing', 'loc': ('response', 0, 'substanceHabits'), 'msg': 'Field required', 'input': {'userID': 'user12345', 'ED': 'Hospital A - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T13:59:00Z', 'generalSymptoms': {'fever': True, 'chills': True, 'fatigue': False, 'weakness': True, 'weightChange': False, 'nightSweats': False}, 'respiratorySymptoms': {'cough': False, 'shortnessOfBreath': True, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': True, 'chestPain': False}, 'gastrointestinalSymptoms': {'nausea': False, 'vomiting': False, 'diarrhea': True, 'constipation': False, 'abdominalPain': False, 'appetiteLoss': True}, 'neurologicalSymptoms': {'headache': True, 'dizziness': False, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': True, 'musclePain': False, 'stiffness': False, 'backPain': True}, 'cardiovascularSymptoms': {'palpitations': False, 'swellinglegsAnkles': True, 'chestPain': False, 'acceleratedHeartbeat': True}, 'skinSymptoms': {'itching': False, 'rash': False, 'colorChange': False, 'swelling': False}, 'allergies': ['peanuts', 'shellfish'], 'medications': ['ibuprofen'], 'duration': '3 days'}}
  {'type': 'missing', 'loc': ('response', 1, 'ticketID'), 'msg': 'Field required', 'input': {'userID': 'user67890', 'ED': 'Hospital B - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T14:01:00Z', 'generalSymptoms': {'fever': False, 'chills': False, 'fatigue': True, 'weakness': True, 'weightChange': True, 'nightSweats': True}, 'respiratorySymptoms': {'cough': True, 'shortnessOfBreath': False, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': False, 'chestPain': True}, 'gastrointestinalSymptoms': {'nausea': True, 'vomiting': False, 'diarrhea': False, 'constipation': True, 'abdominalPain': True, 'appetiteLoss': False}, 'neurologicalSymptoms': {'headache': False, 'dizziness': True, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': False, 'musclePain': True, 'stiffness': True, 'backPain': False}, 'cardiovascularSymptoms': {'palpitations': True, 'swellinglegsAnkles': False, 'chestPain': True, 'acceleratedHeartbeat': False}, 'skinSymptoms': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}, 'allergies': ['dust', 'pollen'], 'medications': [], 'duration': '7 days'}}
  {'type': 'int_parsing', 'loc': ('response', 1, 'userID'), 'msg': 'Input should be a valid integer, unable to parse string as an integer', 'input': 'user67890'}
  {'type': 'missing', 'loc': ('response', 1, 'durationOfSymptoms'), 'msg': 'Field required', 'input': {'userID': 'user67890', 'ED': 'Hospital B - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T14:01:00Z', 'generalSymptoms': {'fever': False, 'chills': False, 'fatigue': True, 'weakness': True, 'weightChange': True, 'nightSweats': True}, 'respiratorySymptoms': {'cough': True, 'shortnessOfBreath': False, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': False, 'chestPain': True}, 'gastrointestinalSymptoms': {'nausea': True, 'vomiting': False, 'diarrhea': False, 'constipation': True, 'abdominalPain': True, 'appetiteLoss': False}, 'neurologicalSymptoms': {'headache': False, 'dizziness': True, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': False, 'musclePain': True, 'stiffness': True, 'backPain': False}, 'cardiovascularSymptoms': {'palpitations': True, 'swellinglegsAnkles': False, 'chestPain': True, 'acceleratedHeartbeat': False}, 'skinSymptoms': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}, 'allergies': ['dust', 'pollen'], 'medications': [], 'duration': '7 days'}}
  {'type': 'missing', 'loc': ('response', 1, 'listAllergies'), 'msg': 'Field required', 'input': {'userID': 'user67890', 'ED': 'Hospital B - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T14:01:00Z', 'generalSymptoms': {'fever': False, 'chills': False, 'fatigue': True, 'weakness': True, 'weightChange': True, 'nightSweats': True}, 'respiratorySymptoms': {'cough': True, 'shortnessOfBreath': False, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': False, 'chestPain': True}, 'gastrointestinalSymptoms': {'nausea': True, 'vomiting': False, 'diarrhea': False, 'constipation': True, 'abdominalPain': True, 'appetiteLoss': False}, 'neurologicalSymptoms': {'headache': False, 'dizziness': True, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': False, 'musclePain': True, 'stiffness': True, 'backPain': False}, 'cardiovascularSymptoms': {'palpitations': True, 'swellinglegsAnkles': False, 'chestPain': True, 'acceleratedHeartbeat': False}, 'skinSymptoms': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}, 'allergies': ['dust', 'pollen'], 'medications': [], 'duration': '7 days'}}
  {'type': 'missing', 'loc': ('response', 1, 'pastMedicalConditions'), 'msg': 'Field required', 'input': {'userID': 'user67890', 'ED': 'Hospital B - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T14:01:00Z', 'generalSymptoms': {'fever': False, 'chills': False, 'fatigue': True, 'weakness': True, 'weightChange': True, 'nightSweats': True}, 'respiratorySymptoms': {'cough': True, 'shortnessOfBreath': False, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': False, 'chestPain': True}, 'gastrointestinalSymptoms': {'nausea': True, 'vomiting': False, 'diarrhea': False, 'constipation': True, 'abdominalPain': True, 'appetiteLoss': False}, 'neurologicalSymptoms': {'headache': False, 'dizziness': True, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': False, 'musclePain': True, 'stiffness': True, 'backPain': False}, 'cardiovascularSymptoms': {'palpitations': True, 'swellinglegsAnkles': False, 'chestPain': True, 'acceleratedHeartbeat': False}, 'skinSymptoms': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}, 'allergies': ['dust', 'pollen'], 'medications': [], 'duration': '7 days'}}
  {'type': 'missing', 'loc': ('response', 1, 'skinSymptoms', 'bruising'), 'msg': 'Field required', 'input': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}}
  {'type': 'missing', 'loc': ('response', 1, 'skinSymptoms', 'wounds'), 'msg': 'Field required', 'input': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}}
  {'type': 'missing', 'loc': ('response', 1, 'psychologicalSymptoms'), 'msg': 'Field required', 'input': {'userID': 'user67890', 'ED': 'Hospital B - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T14:01:00Z', 'generalSymptoms': {'fever': False, 'chills': False, 'fatigue': True, 'weakness': True, 'weightChange': True, 'nightSweats': True}, 'respiratorySymptoms': {'cough': True, 'shortnessOfBreath': False, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': False, 'chestPain': True}, 'gastrointestinalSymptoms': {'nausea': True, 'vomiting': False, 'diarrhea': False, 'constipation': True, 'abdominalPain': True, 'appetiteLoss': False}, 'neurologicalSymptoms': {'headache': False, 'dizziness': True, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': False, 'musclePain': True, 'stiffness': True, 'backPain': False}, 'cardiovascularSymptoms': {'palpitations': True, 'swellinglegsAnkles': False, 'chestPain': True, 'acceleratedHeartbeat': False}, 'skinSymptoms': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}, 'allergies': ['dust', 'pollen'], 'medications': [], 'duration': '7 days'}}
  {'type': 'missing', 'loc': ('response', 1, 'substanceHabits'), 'msg': 'Field required', 'input': {'userID': 'user67890', 'ED': 'Hospital B - Emergency Department', 'consent': True, 'timestamp': '2024-11-04T14:01:00Z', 'generalSymptoms': {'fever': False, 'chills': False, 'fatigue': True, 'weakness': True, 'weightChange': True, 'nightSweats': True}, 'respiratorySymptoms': {'cough': True, 'shortnessOfBreath': False, 'wheezing': False, 'soreThroat': True, 'nasalCongestion': False, 'chestPain': True}, 'gastrointestinalSymptoms': {'nausea': True, 'vomiting': False, 'diarrhea': False, 'constipation': True, 'abdominalPain': True, 'appetiteLoss': False}, 'neurologicalSymptoms': {'headache': False, 'dizziness': True, 'numbness': False, 'confusion': False, 'memoryLoss': False, 'seizures': False}, 'musculoskeletalSymptoms': {'jointPain': False, 'musclePain': True, 'stiffness': True, 'backPain': False}, 'cardiovascularSymptoms': {'palpitations': True, 'swellinglegsAnkles': False, 'chestPain': True, 'acceleratedHeartbeat': False}, 'skinSymptoms': {'itching': True, 'rash': True, 'colorChange': False, 'swelling': False}, 'allergies': ['dust', 'pollen'], 'medications': [], 'duration': '7 days'}}


GitHub Copilot: The error message indicates that there are validation errors when FastAPI tries to serialize the response. Specifically, it seems that some fields are missing or have incorrect types in the response data.

Let's address these issues step by step:

### Step 1: Ensure the [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A33%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") Model is Correct

Ensure that the [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A33%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") model in [`models/VirtualTriage.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A5%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") matches the structure of the data returned from the database.

#### [`models/VirtualTriage.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A5%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition")

```python
from pydantic import BaseModel
from typing import List, Dict, Optional

class GeneralSymptoms(BaseModel):
    fever: bool
    chills: bool
    fatigue: bool
    weakness: bool
    weightChange: bool
    nightSweats: bool

class RespiratorySymptoms(BaseModel):
    cough: bool
    shortnessOfBreath: bool
    wheezing: bool
    soreThroat: bool
    nasalCongestion: bool
    chestPain: bool

class GastrointestinalSymptoms(BaseModel):
    nausea: bool
    vomiting: bool
    diarrhea: bool
    constipation: bool
    abdominalPain: bool
    appetiteLoss: bool

class NeurologicalSymptoms(BaseModel):
    headache: bool
    dizziness: bool
    numbness: bool
    confusion: bool
    memoryLoss: bool
    seizures: bool

class MusculoskeletalSymptoms(BaseModel):
    jointPain: bool
    musclePain: bool
    stiffness: bool
    backPain: bool

class CardiovascularSymptoms(BaseModel):
    palpitations: bool
    swellinglegsAnkles: bool
    chestPain: bool
    acceleratedHeartbeat: bool

class SkinSymptoms(BaseModel):
    itching: bool
    rash: bool
    colorChange: bool
    swelling: bool
    bruising: bool
    wounds: bool

class PsychologicalSymptoms(BaseModel):
    anxiety: bool
    depression: bool
    stress: bool

class SubstanceHabits(BaseModel):
    smoking: bool
    alcohol: bool
    drugs: bool

class VTTicket(BaseModel):
    ticketID: int
    userID: str
    ED: str
    consent: bool
    timestamp: str
    generalSymptoms: GeneralSymptoms
    respiratorySymptoms: RespiratorySymptoms
    gastrointestinalSymptoms: GastrointestinalSymptoms
    neurologicalSymptoms: NeurologicalSymptoms
    musculoskeletalSymptoms: MusculoskeletalSymptoms
    cardiovascularSymptoms: CardiovascularSymptoms
    skinSymptoms: SkinSymptoms
    psychologicalSymptoms: PsychologicalSymptoms
    substanceHabits: SubstanceHabits
    allergies: List[str]
    medications: List[str]
    durationOfSymptoms: str
    listAllergies: List[str]
    pastMedicalConditions: List[str]
```

### Step 2: Ensure the Data Returned from the Database Matches the Model

Ensure that the data returned from the database matches the [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A33%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") model. Update the [`triage_service.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A14%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") file to correctly format the data.

#### [`triage_service.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A14%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition")

```python
from pymongo import MongoClient
from fastapi import HTTPException, status
from models.VirtualTriage import VTTicket
from typing import List

# MongoDB connection
uri = 'mongodb+srv://admin:admin@mrcluster.lrupm.mongodb.net/?retryWrites=true&w=majority&tlsAllowInvalidCertificates=true'
client = MongoClient(uri)
db = client['mr_data']
tickets_collection = db['triage_tickets']

async def get_tickets() -> List[VTTicket]:
    try:
        tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
        return [VTTicket(**ticket) for ticket in tickets]
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))

async def create_ticket(ticket: VTTicket) -> VTTicket:
    try:
        ticket_dict = ticket.dict()
        tickets_collection.insert_one(ticket_dict)
        return ticket
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))

async def update_ticket(ticket_id: int, ticket: VTTicket) -> VTTicket:
    try:
        result = tickets_collection.update_one({"

ticket

ID": ticket_id}, {"$set": ticket.dict()})
        if result.matched_count == 0:
            raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Ticket not found")
        return ticket
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))

async def delete_ticket(ticket_id: int) -> dict:
    try:
        result = tickets_collection.delete_one({"ticketID": ticket_id})
        if result.deleted_count == 0:
            raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Ticket not found")
        return {"message": "Ticket deleted successfully"}
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))
```

### Step 3: Test the Endpoint Again

Restart your FastAPI server and test the endpoint again using cURL:

```bash
uvicorn main:app --reload
curl -X GET http://127.0.0.1:8000/triage/tickets
```

### Summary

By ensuring that the [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A1%2C%22character%22%3A33%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") model matches the structure of the data returned from the database and updating the [`triage_service.py`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fapi%2Ftriage_routes.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A14%7D%7D%5D%2C%22149f6d99-7f0f-4a34-939d-baf0a8d45147%22%5D "Go to definition") file to correctly format the data, you should be able to resolve the validation errors and successfully fetch the triage tickets.

liamtannerr: The structure in the database is wrong. Please create a JSON file to create 2 VTTickets that I can put in the database that match my VirtualTriage.py file

GitHub Copilot: Sure, I'll create a JSON file with two [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A64%2C%22character%22%3A6%7D%7D%5D%2C%225ca2bba3-85e9-4bed-82d4-cb1c14c65696%22%5D "Go to definition") objects that match the structure defined in your 

VirtualTriage.py

 file.

### Sample JSON File: `sample_tickets.json`

```json
[
    {
        "ticketID": 1,
        "userID": 12345,
        "ED": "Hospital A - Emergency Department",
        "durationOfSymptoms": "3 days",
        "listAllergies": ["peanuts", "shellfish"],
        "pastMedicalConditions": ["asthma", "diabetes"],
        "generalSymptoms": {
            "fever": true,
            "chills": true,
            "fatigue": false,
            "weakness": true,
            "weightChange": false,
            "nightSweats": false
        },
        "respiratorySymptoms": {
            "cough": false,
            "shortnessOfBreath": true,
            "wheezing": false,
            "soreThroat": true,
            "nasalCongestion": true,
            "chestPain": false
        },
        "gastrointestinalSymptoms": {
            "nausea": false,
            "vomiting": false,
            "diarrhea": true,
            "constipation": false,
            "abdominalPain": false,
            "appetiteLoss": true
        },
        "neurologicalSymptoms": {
            "headache": true,
            "dizziness": false,
            "numbness": false,
            "confusion": false,
            "memoryLoss": false,
            "seizures": false
        },
        "musculoskeletalSymptoms": {
            "jointPain": true,
            "musclePain": false,
            "stiffness": false,
            "backPain": true
        },
        "cardiovascularSymptoms": {
            "palpitations": false,
            "swellinglegsAnkles": true,
            "chestPain": false,
            "acceleratedHeartbeat": true
        },
        "skinSymptoms": {
            "rash": false,
            "itching": false,
            "bruising": false,
            "wounds": false
        },
        "psychologicalSymptoms": {
            "anxiety": true,
            "depression": false,
            "moodSwings": false,
            "sleepPatternChanges": true
        },
        "substanceHabits": {
            "alcohol": false,
            "smoking": false,
            "drugs": false
        },
        "consent": true,
        "timestamp": "2024-11-04T13:59:00Z"
    },
    {
        "ticketID": 2,
        "userID": 67890,
        "ED": "Hospital B - Emergency Department",
        "durationOfSymptoms": "7 days",
        "listAllergies": ["dust", "pollen"],
        "pastMedicalConditions": ["hypertension", "allergies"],
        "generalSymptoms": {
            "fever": false,
            "chills": false,
            "fatigue": true,
            "weakness": true,
            "weightChange": true,
            "nightSweats": true
        },
        "respiratorySymptoms": {
            "cough": true,
            "shortnessOfBreath": false,
            "wheezing": false,
            "soreThroat": true,
            "nasalCongestion": false,
            "chestPain": true
        },
        "gastrointestinalSymptoms": {
            "nausea": true,
            "vomiting": false,
            "diarrhea": false,
            "constipation": true,
            "abdominalPain": true,
            "appetiteLoss": false
        },
        "neurologicalSymptoms": {
            "headache": false,
            "dizziness": true,
            "numbness": false,
            "confusion": false,
            "memoryLoss": false,
            "seizures": false
        },
        "musculoskeletalSymptoms": {
            "jointPain": false,
            "musclePain": true,
            "stiffness": true,
            "backPain": false
        },
        "cardiovascularSymptoms": {
            "palpitations": true,
            "swellinglegsAnkles": false,
            "chestPain": true,
            "acceleratedHeartbeat": false
        },
        "skinSymptoms": {
            "rash": true,
            "itching": true,
            "bruising": false,
            "wounds": false
        },
        "psychologicalSymptoms": {
            "anxiety": false,
            "depression": true,
            "moodSwings": true,
            "sleepPatternChanges": false
        },
        "substanceHabits": {
            "alcohol": true,
            "smoking": false,
            "drugs": false
        },
        "consent": true,
        "timestamp": "2024-11-04T14:01:00Z"
    }
]
```

### Instructions to Insert Data into MongoDB

1. **Save the JSON file**: Save the above JSON content into a file named `sample_tickets.json`.

2. **Insert the JSON data into MongoDB**: Use the `mongoimport` tool to insert the data into your MongoDB collection.

```bash
mongoimport --uri "mongodb+srv://admin:admin@mrcluster.lrupm.mongodb.net/mr_data" --collection triage_tickets --file sample_tickets.json --jsonArray
```

### Summary

By following these steps, you will have two [`VTTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_back%2Fmodels%2FVirtualTriage.py%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A64%2C%22character%22%3A6%7D%7D%5D%2C%225ca2bba3-85e9-4bed-82d4-cb1c14c65696%22%5D "Go to definition") objects in your MongoDB collection that match the structure defined in your 

VirtualTriage.py

 file. This should resolve the validation errors and allow you to successfully fetch the triage tickets.

liamtannerr: This seemed to work: liamtanner@w134-87-173-070 Team-14 % curl -X GET http://127.0.0.1:8000/api/triage-tickets
[{"ticketID":1,"userID":12345,"ED":"Hospital A - Emergency Department","durationOfSymptoms":"3 days","listAllergies":["peanuts","shellfish"],"pastMedicalConditions":["asthma","diabetes"],"generalSymptoms":{"fever":true,"chills":true,"fatigue":false,"weakness":true,"weightChange":false,"nightSweats":false},"respiratorySymptoms":{"cough":false,"shortnessOfBreath":true,"wheezing":false,"soreThroat":true,"nasalCongestion":true,"chestPain":false},"gastrointestinalSymptoms":{"nausea":false,"vomiting":false,"diarrhea":true,"constipation":false,"abdominalPain":false,"appetiteLoss":true},"neurologicalSymptoms":{"headache":true,"dizziness":false,"numbness":false,"confusion":false,"memoryLoss":false,"seizures":false},"musculoskeletalSymptoms":{"jointPain":true,"musclePain":false,"stiffness":false,"backPain":true},"cardiovascularSymptoms":{"palpitations":false,"swellinglegsAnkles":true,"chestPain":false,"acceleratedHeartbeat":true},"skinSymptoms":{"rash":false,"itching":false,"bruising":false,"wounds":false},"psychologicalSymptoms":{"anxiety":true,"depression":false,"moodSwings":false,"sleepPatternChanges":true},"substanceHabits":{"alcohol":false,"smoking":false,"drugs":false},"consent":true,"timestamp":"2024-11-04T13:59:00Z"},{"ticketID":2,"userID":67890,"ED":"Hospital B - Emergency Department","durationOfSymptoms":"7 days","listAllergies":["dust","pollen"],"pastMedicalConditions":["hypertension","allergies"],"generalSymptoms":{"fever":false,"chills":false,"fatigue":true,"weakness":true,"weightChange":true,"nightSweats":true},"respiratorySymptoms":{"cough":true,"shortnessOfBreath":false,"wheezing":false,"soreThroat":true,"nasalCongestion":false,"chestPain":true},"gastrointestinalSymptoms":{"nausea":true,"vomiting":false,"diarrhea":false,"constipation":true,"abdominalPain":true,"appetiteLoss":false},"neurologicalSymptoms":{"headache":false,"dizziness":true,"numbness":false,"confusion":false,"memoryLoss":false,"seizures":false},"musculoskeletalSymptoms":{"jointPain":false,"musclePain":true,"stiffness":true,"backPain":false},"cardiovascularSymptoms":{"palpitations":true,"swellinglegsAnkles":false,"chestPain":true,"acceleratedHeartbeat":false},"skinSymptoms":{"rash":true,"itching":true,"bruising":false,"wounds":false},"psychologicalSymptoms":{"anxiety":false,"depression":true,"moodSwings":true,"sleepPatternChanges":false},"substanceHabits":{"alcohol":true,"smoking":false,"drugs":false},"consent":true,"timestamp":"2024-11-04T14:01:00Z"}]%    
liamtanner@w134-87-173-070 Team-14 % 

Workspace: It looks like your backend API is working correctly and returning the expected data. Now, you need to ensure that your frontend component, [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2258231c09-08ec-467f-8fce-b7781dd5eab6%22%5D "Go to definition"), correctly fetches and displays this data.

Here is the relevant part of your [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2258231c09-08ec-467f-8fce-b7781dd5eab6%22%5D "Go to definition") component:

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');  // Make sure this matches your backend route
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies?.join(', ') || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID}
            <div><strong>Timestamp:</strong> {ticket.timestamp}</div>
            <div><strong>Allergies:</strong> {ticket.listAllergies?.join(', ') || 'None'}</div>
            <div><strong>Duration:</strong> {ticket.durationOfSymptoms || 'N/A'}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

Make sure that the backend route `/api/triage-tickets` is correctly set up to handle the GET request and return the data in the expected format. If everything is set up correctly, your [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2258231c09-08ec-467f-8fce-b7781dd5eab6%22%5D "Go to definition") component should fetch and display the triage tickets as intended.

liamtannerr: Can i just use nmp run dev now?

GitHub Copilot: Yes, you can run your React development server using `npm run dev` (or `npm start` if that's the script defined in your `package.json`).

### Step 1: Start the React Development Server

Run the following command in your terminal:

```bash
npm run dev
```

or if your `package.json` uses `start`:

```bash
npm start
```

### Step 2: Verify the Frontend

Navigate to `http://localhost:3000/nurseWaiting` in your browser to see the updated [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2292953887-2c3b-43a9-bea5-6562278cac54%22%5D "Go to definition") component fetching and displaying triage tickets from the database.

### Summary

By running the React development server, you should be able to see the [`NurseWaiting`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%2292953887-2c3b-43a9-bea5-6562278cac54%22%5D "Go to definition") component in action, fetching data from your FastAPI backend and displaying it correctly. If you encounter any issues, make sure to check the browser console and terminal for any error messages.

liamtannerr: Running "npm run dev" causes this in the other terminal: "(venv) liamtanner@Liams-Air mr_back % uvicorn main:app --reload

INFO:     Will watch for changes in these directories: ['/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [7974] using StatReload
INFO:     Started server process [7976]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     127.0.0.1:64504 - "GET /api/triage-tickets HTTP/1.1" 200 OK
INFO:     127.0.0.1:64605 - "OPTIONS /auth/user HTTP/1.1" 200 OK
INFO:     127.0.0.1:64606 - "OPTIONS /auth/user HTTP/1.1" 200 OK
INFO:     127.0.0.1:64605 - "GET /auth/user HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:64606 - "GET /auth/user HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:64620 - "GET /auth/user HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:64620 - "GET /auth/user HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:64651 - "GET /auth/user HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:64651 - "GET /auth/user HTTP/1.1" 401 Unauthorized
^CINFO:     Shutting down
INFO:     Waiting for application shutdown.
INFO:     Application shutdown complete.
INFO:     Finished server process [7976]
INFO:     Stopping reloader process [7974]
(venv) liamtanner@Liams-Air mr_back % uvicorn main:app --reload

INFO:     Will watch for changes in these directories: ['/Users/liamtanner/Downloads/Seng350/Team-14/app/mr_back']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [8310] using StatReload
INFO:     Started server process [8313]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     127.0.0.1:64687 - "GET /auth/user HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:64691 - "GET /auth/user HTTP/1.1" 401 Unauthorized"

GitHub Copilot: The logs indicate that your FastAPI server is running and successfully serving the `/api/triage-tickets` endpoint, but there are repeated unauthorized requests to the `/auth/user` endpoint.

### Step 1: Verify the `/auth/user` Endpoint

Ensure that the `/auth/user` endpoint is correctly implemented and that it handles authentication properly. If this endpoint requires authentication, make sure you are providing the necessary credentials or tokens.

### Step 2: Check the Frontend Code

Ensure that your frontend code is correctly handling authentication and making requests to the `/auth/user` endpoint with the necessary credentials.

### Step 3: Update the [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ed5bdc64-298c-414e-a5f8-fa3e2bd691e5%22%5D "Go to definition") Component

Ensure that the [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ed5bdc64-298c-414e-a5f8-fa3e2bd691e5%22%5D "Go to definition") component is correctly fetching data from the `/api/triage-tickets` endpoint and handling any authentication requirements.

#### [`NurseWaiting.js`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A2%2C%22character%22%3A6%7D%7D%5D%2C%22ed5bdc64-298c-414e-a5f8-fa3e2bd691e5%22%5D "Go to definition")

```javascript
import React, { useEffect, useState } from 'react';

const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    // Fetch data from the backend
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies?.join(', ') || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID}
            <div><strong>Timestamp:</strong> {ticket.timestamp}</div>
            <div><strong>Allergies:</strong> {ticket.listAllergies?.join(', ') || 'None'}</div>
            <div><strong>Duration:</strong> {ticket.durationOfSymptoms || 'N/A'}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

### Step 4: Verify Authentication

Ensure that your frontend is correctly handling authentication. If the `/auth/user` endpoint requires authentication, make sure you are providing the necessary credentials or tokens in your requests.

### Summary

By following these steps, you should be able to run your React development server and ensure that your frontend is correctly fetching and displaying data from the backend. If you encounter any issues, make sure to check the browser console and terminal for any error messages.

liamtannerr: what design patterns manifest in my project

GitHub Copilot: Your project demonstrates several design patterns commonly used in web development. Here are a few that can be identified from the provided code and context:

### 1. **Model-View-Controller (MVC) Pattern**

The MVC pattern is evident in the separation of concerns between the data models, the API routes (controllers), and the frontend components (views).

- **Model**: The `VTTicket` model in `VirtualTriage.py` defines the structure of the data.
- **View**: The `NurseWaiting.js` React component is responsible for rendering the user interface.
- **Controller**: The FastAPI routes in `triage_routes.py` handle the HTTP requests and interact with the data models.

### 2. **Repository Pattern**

The repository pattern is used to abstract the data access logic. This can be seen in the `triage_service.py` file, where functions like `get_tickets`, `create_ticket`, `update_ticket`, and `delete_ticket` interact with the MongoDB database.

### 3. **Dependency Injection**

FastAPI uses dependency injection to manage dependencies. For example, the database connection and services can be injected into the route handlers.

### 4. **Observer Pattern**

React's `useEffect` hook can be seen as an implementation of the observer pattern. It allows the component to react to changes in state or props and perform side effects like data fetching.

### 5. **Factory Pattern**

The factory pattern is used in the creation of the `VTTicket` instances from the data fetched from the database. The `VTTicket` model's constructor (`__init__` method) acts as a factory method to create instances of the model.

### 6. **Composite Pattern**

The composite pattern is evident in the way the `NurseWaiting.js` component renders nested components. The [`selectedTicket`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2FUsers%2Fliamtanner%2FDownloads%2FSeng350%2FTeam-14%2Fapp%2Fmr_ed%2Fsrc%2Fcomponents%2FnurseWaiting.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A28%2C%22character%22%3A6%7D%7D%5D%2C%2291f670bd-a8c9-4835-8bb2-a5f282bce781%22%5D "Go to definition") object contains nested objects for symptoms, which are rendered as nested lists in the UI.

### 7. **Decorator Pattern**

The decorator pattern is used in FastAPI for middleware and route decorators. For example, the `@router.get` decorator in `triage_routes.py` adds functionality to the route handler functions.

### Summary

Your project demonstrates a combination of design patterns that help in organizing the code, promoting reusability, and maintaining separation of concerns. These patterns include MVC, repository, dependency injection, observer, factory, composite, and decorator patterns.

liamtannerr: Does the chain of responsibilities design pattern have anything to do with CORS

GitHub Copilot: The Chain of Responsibility (CoR) design pattern and Cross-Origin Resource Sharing (CORS) are two distinct concepts that serve different purposes in software design and web development.

### Chain of Responsibility Design Pattern

The Chain of Responsibility pattern is a behavioral design pattern that allows an object to pass a request along a chain of potential handlers until the request is handled. Each handler in the chain either processes the request or passes it to the next handler in the chain.

#### Example Use Case

In a web application, the Chain of Responsibility pattern might be used to handle a series of middleware functions that process an HTTP request. Each middleware function can either handle the request or pass it to the next function in the chain.

### Cross-Origin Resource Sharing (CORS)

CORS is a security feature implemented by web browsers to control how resources on a web page can be requested from another domain outside the domain from which the resource originated. It is a mechanism that uses HTTP headers to allow a server to indicate any other origins (domain, scheme, or port) from which a browser should permit loading resources.

#### Example Use Case

In a web application, CORS is configured to allow or restrict cross-origin requests. For example, a frontend application running on `http://localhost:3000` might need to make requests to a backend API running on `http://localhost:8000`. CORS headers need to be set on the backend to allow these requests.

### Relationship Between CoR and CORS

While both concepts can be used in the context of handling HTTP requests, they serve different purposes:

- **Chain of Responsibility**: This pattern is used to create a chain of handlers that can process a request in sequence. It is more about structuring the code and handling requests in a flexible and decoupled manner.
- **CORS**: This is a security feature that controls how web applications can make requests to different domains. It is about configuring the server to allow or restrict cross-origin requests.

### Example of CORS Configuration in FastAPI

In your FastAPI application, you might configure CORS using middleware. This is not directly related to the Chain of Responsibility pattern but is an example of how middleware can be used to handle HTTP requests.

#### `main.py`

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from api.auth_routes import router as auth_router
from api.triage_routes import router as triage_router

app = FastAPI()

origins = [
    "http://localhost",
    "http://localhost:3000"
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth_router, prefix="/auth")
app.include_router(triage_router, prefix="/api")

@app.get('/')
def homepage():
    return {'message': 'Welcome to the homepage'}
```

### Summary

The Chain of Responsibility pattern and CORS are different concepts. The Chain of Responsibility pattern is used to create a chain of handlers for processing requests, while CORS is a security feature that controls cross-origin requests. They can both be used in the context of handling HTTP requests, but they serve different purposes and are not directly related.

liamtannerr: Can you expand upon the decorator, observer, factory and MVC design patterns that you found in my project?

GitHub Copilot: Certainly! Let's expand on how the Decorator, Observer, Factory, and MVC design patterns manifest in your project.

### 1. Decorator Pattern

The Decorator pattern allows behavior to be added to individual objects, dynamically, without affecting the behavior of other objects from the same class. In your project, this pattern is evident in the use of decorators in FastAPI.

#### Example in FastAPI:

- **Route Decorators**: The `@router.get`, `@router.post`, `@router.put`, and `@router.delete` decorators in `triage_routes.py` add routing behavior to the functions they decorate.

```python
@router.get("/tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()
```

- **Middleware Decorators**: The `@app.middleware` decorator can be used to add middleware to the FastAPI application.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 2. Observer Pattern

The Observer pattern is used to allow an object to notify other objects about changes in its state. In your project, this pattern is evident in the use of React's `useEffect` hook, which allows components to react to changes in state or props.

#### Example in React:

- **useEffect Hook**: The `useEffect` hook in `NurseWaiting.js` observes changes in the component's state and performs side effects like data fetching.

```javascript
useEffect(() => {
  const fetchTickets = async () => {
    try {
      const response = await fetch('/api/triage-tickets');
      const data = await response.json();
      setTickets(data);
    } catch (error) {
      console.error('Error fetching tickets:', error);
    } finally {
      setLoading(false);
    }
  };

  fetchTickets();
}, []);
```

### 3. Factory Pattern

The Factory pattern is used to create objects without specifying the exact class of object that will be created. In your project, this pattern is evident in the creation of `VTTicket` instances from the data fetched from the database.

#### Example in FastAPI:

- **Creating VTTicket Instances**: The `VTTicket` model's constructor acts as a factory method to create instances of the model from the data returned by the database.

```python
async def get_tickets() -> List[VTTicket]:
    try:
        tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
        return [VTTicket(**ticket) for ticket in tickets]
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))
```

### 4. Model-View-Controller (MVC) Pattern

The MVC pattern separates an application into three main components: Model, View, and Controller. This separation helps in organizing the code and promoting reusability and maintainability.

#### Example in Your Project:

- **Model**: The `VTTicket` model in `VirtualTriage.py` defines the structure of the data.

```python
class VTTicket(BaseModel):
    ticketID: int
    userID: str
    ED: str
    consent: bool
    timestamp: str
    generalSymptoms: GeneralSymptoms
    respiratorySymptoms: RespiratorySymptoms
    gastrointestinalSymptoms: GastrointestinalSymptoms
    neurologicalSymptoms: NeurologicalSymptoms
    musculoskeletalSymptoms: MusculoskeletalSymptoms
    cardiovascularSymptoms: CardiovascularSymptoms
    skinSymptoms: SkinSymptoms
    psychologicalSymptoms: PsychologicalSymptoms
    substanceHabits: SubstanceHabits
    allergies: List[str]
    medications: List[str]
    durationOfSymptoms: str
    listAllergies: List[str]
    pastMedicalConditions: List[str]
```

- **View**: The `NurseWaiting.js` React component is responsible for rendering the user interface.

```javascript
const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies?.join(', ') || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID}
            <div><strong>Timestamp:</strong> {ticket.timestamp}</div>
            <div><strong>Allergies:</strong> {ticket.listAllergies?.join(', ') || 'None'}</div>
            <div><strong>Duration:</strong> {ticket.durationOfSymptoms || 'N/A'}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

- **Controller**: The FastAPI routes in `triage_routes.py` handle the HTTP requests and interact with the data models.

```python
from fastapi import APIRouter, Depends
from models.VirtualTriage import VTTicket
from services.triage_service import get_tickets, create_ticket, update_ticket, delete_ticket
from typing import List

router = APIRouter()

@router.get("/tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()

@router.post("/tickets", response_model=VTTicket)
async def create_new_ticket(ticket: VTTicket):
    return await create_ticket(ticket)

@router.put("/tickets/{ticket_id}", response_model=VTTicket)
async def update_existing_ticket(ticket_id: int, ticket: VTTicket):
    return await update_ticket(ticket_id, ticket)

@router.delete("/tickets/{ticket_id}", response_model=dict)
async def delete_existing_ticket(ticket_id: int):
    return await delete_ticket(ticket_id)
```

### Summary

Your project demonstrates the use of several design patterns, including the Decorator, Observer, Factory, and MVC patterns. These patterns help in organizing the code, promoting reusability, and maintaining separation of concerns. The Decorator pattern is used in FastAPI for route and middleware decorators, the Observer pattern is used in React's `useEffect` hook, the Factory pattern is used in creating `VTTicket` instances, and the MVC pattern is evident in the separation of models, views, and controllers.

liamtannerr: What are some common design patterns used in web development?

GitHub Copilot: In web development, several design patterns are commonly used to solve recurring problems, promote code reusability, and maintain a clean and organized codebase. Here are some of the most common design patterns:

### 1. Model-View-Controller (MVC)

The MVC pattern separates an application into three main components:
- **Model**: Manages the data and business logic.
- **View**: Handles the presentation layer and user interface.
- **Controller**: Acts as an intermediary between the Model and View, handling user input and updating the Model and View accordingly.

### 2. Model-View-ViewModel (MVVM)

MVVM is similar to MVC but introduces a ViewModel component:
- **Model**: Manages the data and business logic.
- **View**: Handles the presentation layer and user interface.
- **ViewModel**: Acts as an intermediary between the View and Model, managing the state and logic needed for the View.

### 3. Singleton

The Singleton pattern ensures that a class has only one instance and provides a global point of access to it. This is useful for managing shared resources like configuration settings or database connections.

### 4. Factory

The Factory pattern provides an interface for creating objects without specifying the exact class of object that will be created. This is useful for creating objects that share a common interface but may have different implementations.

### 5. Observer

The Observer pattern allows an object (the subject) to notify other objects (observers) about changes in its state. This is useful for implementing event-driven systems where changes in one part of the application need to be reflected in other parts.

### 6. Decorator

The Decorator pattern allows behavior to be added to individual objects, dynamically, without affecting the behavior of other objects from the same class. This is useful for adding functionality to objects in a flexible and reusable way.

### 7. Strategy

The Strategy pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. This allows the algorithm to vary independently from the clients that use it.

### 8. Repository

The Repository pattern abstracts the data access logic and provides a collection-like interface for accessing domain objects. This promotes a clean separation between the data access layer and the business logic.

### 9. Dependency Injection

Dependency Injection is a technique where an object receives its dependencies from an external source rather than creating them itself. This promotes loose coupling and makes the code more testable.

### 10. Chain of Responsibility

The Chain of Responsibility pattern allows a request to be passed along a chain of handlers. Each handler can either process the request or pass it to the next handler in the chain. This is useful for implementing middleware in web applications.

### 11. Command

The Command pattern encapsulates a request as an object, thereby allowing for parameterization of clients with queues, requests, and operations. This is useful for implementing undo/redo functionality and for handling complex user interactions.

### 12. Proxy

The Proxy pattern provides a surrogate or placeholder for another object to control access to it. This is useful for implementing lazy loading, access control, and logging.

### 13. Adapter

The Adapter pattern allows incompatible interfaces to work together by converting the interface of a class into another interface that a client expects. This is useful for integrating third-party libraries or legacy code.

### 14. Composite

The Composite pattern allows you to compose objects into tree structures to represent part-whole hierarchies. This is useful for implementing complex user interfaces and hierarchical data structures.

### Summary

These design patterns help in organizing the code, promoting reusability, and maintaining separation of concerns in web development. By understanding and applying these patterns, developers can create more maintainable and scalable applications.

liamtannerr: what architectural availability patterns are implemented in our code

GitHub Copilot: Architectural availability patterns are design strategies used to ensure that a system remains operational and accessible, even in the face of failures or high load. While your current codebase primarily focuses on the application logic and user interface, there are some architectural availability patterns that can be inferred or are commonly implemented in web applications like yours.

### 1. **Load Balancing**

Although not explicitly shown in your code, load balancing is a common pattern used to distribute incoming network traffic across multiple servers. This ensures that no single server becomes a bottleneck, improving both availability and performance.

### 2. **Failover**

Failover mechanisms ensure that if one component fails, another can take over without causing a disruption in service. This is often implemented at the database level or with redundant servers.

### 3. **Replication**

Replication involves maintaining copies of data across multiple servers or databases. This ensures that if one database goes down, another can serve the data, improving availability. MongoDB, for example, supports replication natively.

### 4. **Caching**

Caching is used to store frequently accessed data in memory, reducing the load on the database and improving response times. While not shown in your code, caching can be implemented using tools like Redis or Memcached.

### 5. **Health Checks**

Health checks are used to monitor the status of various components in the system. If a component is found to be unhealthy, it can be restarted or replaced. This is often implemented in conjunction with load balancers and container orchestration tools like Kubernetes.

### 6. **Rate Limiting**

Rate limiting controls the number of requests a user can make to a service within a given time period. This helps to prevent abuse and ensures that the service remains available to all users.

### 7. **Circuit Breaker**

The Circuit Breaker pattern is used to detect failures and prevent the application from trying to perform an action that is likely to fail. This helps to maintain system stability and availability.

### 8. **Auto-Scaling**

Auto-scaling automatically adjusts the number of running instances based on the current load. This ensures that the system can handle varying levels of traffic without manual intervention.

### 9. **Redundancy**

Redundancy involves having multiple instances of critical components so that if one fails, others can take over. This is often implemented at the server, database, and network levels.

### 10. **Graceful Degradation**

Graceful degradation ensures that the system continues to operate in a reduced functionality mode if some components fail. This helps to maintain availability even when parts of the system are down.

### Specific Implementations in Your Code

While your code primarily focuses on application logic and user interface, here are some inferred patterns:

- **Load Balancing and Failover**: If your FastAPI application is deployed behind a load balancer, it can distribute traffic across multiple instances, ensuring high availability.
- **Replication**: If your MongoDB database is set up with replication, it ensures data availability even if one node fails.
- **Health Checks**: FastAPI and Uvicorn can be configured with health check endpoints to monitor the application's status.
- **Caching**: Although not shown, caching can be implemented to improve performance and availability.

### Example: Health Check Endpoint in FastAPI

You can add a health check endpoint to your FastAPI application to monitor its status:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
def health_check():
    return {"status": "ok"}
```

### Summary

While your current codebase focuses on application logic and user interface, several architectural availability patterns can be inferred or are commonly implemented in web applications like yours. These include load balancing, failover, replication, caching, health checks, rate limiting, circuit breaker, auto-scaling, redundancy, and graceful degradation. Implementing these patterns helps to ensure that your system remains operational and accessible, even in the face of failures or high load.

ERICH PUT STATE PATTERN HERE:


## Design Diagrams and System Description

Update all the previous UML Diagrams and the System Description according to feasibility and changed requirements. This should be in detail as to why they were changed and not feasible.

## Contributions

Summarize the contributions made by each team member. (Point out the sections/parts each group member was "most responsible" for.)