


# Chapter 02 — Assignment: Igniting Our App

## Theory Assignment

### 1. What is NPM?
**NPM** stands for Node Package Manager.  
It is a package manager for JavaScript and Node.js. We use NPM to install, manage, update, and remove packages required for our projects.

For example:
```bash
npm install react
```
This command installs the React package into our project.

---

### 2. What is Parcel/Webpack? Why do we need it?
Parcel and Webpack are **module bundlers** used in frontend applications.  

A frontend project can contain many JavaScript, CSS, image, and other files. Bundlers process these files and create optimized files that can be efficiently delivered to the browser.

They provide features such as:
- Bundling
- Minification
- Tree shaking
- Code splitting
- Caching
- Hot Module Replacement (HMR)
- Asset optimization
- Development and production builds

We need bundlers because they help us manage our application's files and dependencies and optimize the application for better performance.

---

### 3. What is `.parcel-cache`?
`.parcel-cache` is a folder created by Parcel to store cached build information.  
Parcel uses this cache so that it does not have to process everything again when we make small changes. This makes development and subsequent builds faster.  

We normally add `.parcel-cache` to `.gitignore` because it is generated automatically.

---

### 4. What is `npx`?
`npx` is a command-line tool that comes with NPM.  
It is used to execute packages or command-line tools without manually installing them globally.

For example:
```bash
npx parcel index.html
```
Here, `npx` runs Parcel for our project.

**In simple terms:**
- `npm install` → installs a package
- `npx` → runs a package or command

---

### 5. What is the difference between `dependencies` and `devDependencies`?
**Dependencies** are packages that our application needs to run.
```json
"dependencies": {
  "react": "^19.0.0",
  "react-dom": "^19.0.0"
}
```

**devDependencies** are packages that are mainly required during development, testing, or building.
```json
"devDependencies": {
  "parcel": "^2.15.0"
}
```

**Simple Difference:**

| Feature | `dependencies` | `devDependencies` |
| :--- | :--- | :--- |
| **Requirement** | Required by the application | Mainly required during development/build |
| **Example** | React | Parcel |
| **Usage** | Used by the application in production | Used to develop or build the application |

---

### 6. What is Tree Shaking?
Tree shaking is the process of removing unused code from the final bundle.  
For example, if we import three functions but use only one of them, the bundler can remove the unused functions from the production bundle.

This helps to:
- Reduce bundle size
- Reduce unnecessary code
- Improve application performance

---

### 7. What is Hot Module Replacement (HMR)?
Hot Module Replacement (HMR) allows us to see changes in our application without completely refreshing the browser.  
For example, if we change some CSS or JavaScript while developing, Parcel can automatically update the changed part of the application. This makes development faster and easier.

---

### 8. List down your favourite 5 superpowers of Parcel and describe any 3
My favourite five Parcel features are:
1. Hot Module Replacement
2. Fast bundling
3. Tree shaking
4. Code splitting
5. Caching

**Descriptions:**
1. **Hot Module Replacement**: HMR automatically updates the changed part of our application in the browser. We don't have to manually refresh the page every time we make a change.
2. **Caching**: Parcel stores information about previous builds in `.parcel-cache`. When we build the application again, Parcel can reuse information that has not changed. This makes builds faster.
3. **Tree Shaking**: Tree shaking removes unused code from the final bundle. This reduces the size of the application and can improve performance.

---

### 9. What is `.gitignore`? What should we add and not add into it?
`.gitignore` is a file used by Git to specify files and folders that should not be tracked by Git.

For example:
```text
node_modules/
.parcel-cache/
dist/
.env
```

- **We should add**: Generated files, dependencies, cache folders, build output, and sensitive environment files.
- **We should not add**: Important source code or project configuration files that are required to run the project.

| Usually Ignored | Usually Committed |
| :--- | :--- |
| `node_modules/` | `src/` |
| `.parcel-cache/` | `package.json` |
| `dist/` | `package-lock.json` |
| `.env` | `.gitignore` |
| | `README.md` |

---

### 10. What is the difference between `package.json` and `package-lock.json`?
**`package.json`**  
Contains information about our project, such as:
- Project name
- Version
- Scripts
- Dependencies
- Dev dependencies

```json
{
  "scripts": {
    "start": "parcel index.html",
    "build": "parcel build index.html"
  }
}
```

**`package-lock.json`**  
Contains the exact versions of installed packages and their dependencies. It helps make sure that the same dependency versions are installed across different environments.

**Simple difference:**  
- `package.json` tells us *what* packages our project needs.  
- `package-lock.json` records the *exact* dependency versions that were installed.

---

### 11. Why should I not modify `package-lock.json`?
We should normally not manually modify `package-lock.json` because NPM manages this file automatically. When we install, remove, or update packages, NPM updates the lock file.

For example:
```bash
npm install react
```
NPM will update the required files automatically. Manually changing `package-lock.json` can cause dependency inconsistencies and installation problems.

*Note: We should commit `package-lock.json` to Git, but we normally don't edit it manually.*

---

### 12. What is `node_modules`? Is it a good idea to push that on Git?
`node_modules` is the folder where NPM stores all the packages installed for our project. When we run `npm install`, NPM creates or updates the `node_modules` folder.

We should **not** push `node_modules` to Git because:
- It can be very large.
- It contains packages that can be downloaded again.
- It unnecessarily increases repository size.
- `npm install` can recreate it using `package.json` and `package-lock.json`.

Therefore, we add `node_modules/` to `.gitignore`.

---

### 13. What is the `dist` folder?
`dist` stands for **distribution**.  
It usually contains the files generated when we create a production build of our application.

For example:
```bash
npm run build
```
Parcel processes and optimizes our source code and creates production-ready files inside the `dist` folder. The `dist` folder is generated automatically, so we generally don't need to push it to Git for this type of project.

---

### 14. What is Browserslist?
Browserslist is a configuration used to specify which browsers our application should support.

For example:
```json
"browserslist": [
  "last 2 versions",
  "not dead",
  "not ie 11"
]
```
This information is used by frontend tools to make our application compatible with the browsers we choose.

---

## Different Bundlers

- **Parcel**: A frontend build tool and bundler that is known for being easy to set up and requiring very little configuration.  
  *Example:* `npx parcel index.html`
- **Webpack**: A powerful and highly configurable module bundler. It provides a lot of control over how an application is built, but it generally requires more configuration than Parcel.
- **Vite**: A modern frontend build tool that provides a very fast development experience. It uses modern browser features during development and creates an optimized production build.

**Simple Comparison:**

| Tool | Main Feature |
| :--- | :--- |
| **Parcel** | Easy setup and minimal configuration |
| **Webpack** | Powerful and highly configurable |
| **Vite** | Very fast modern development experience |

---

## What are `^` (Caret) and `~` (Tilde)?
These symbols are used with package versions in `package.json`.  
For example: `"react": "^19.0.0"`

### Caret `^`
The caret generally allows updates to **minor and patch** versions within the same major version.  
For example, `^19.0.0` can generally allow versions such as:
- `19.1.0`
- `19.2.0`
- `19.0.5`  
But **not** `20.0.0` (because that changes the major version).

### Tilde `~`
The tilde generally allows updates to **patch** versions within the same minor version.  
For example, `~19.0.0` can generally allow:
- `19.0.1`
- `19.0.2`
- `19.0.5`  
But **not** `19.1.0`.

**Easy way to remember:**
- `^` → minor + patch updates within the major version
- `~` → patch updates within the minor version

---

## Script Types in HTML
The `<script>` element is used to include JavaScript in HTML.

### Normal Script
```html
<script src="app.js"></script>
```
The browser loads and executes the script according to the normal script loading behavior.

### `defer`
```html
<script src="app.js" defer></script>
```
The browser downloads the script while parsing the HTML but executes it **after** the HTML has been parsed. This is useful when the script needs to work with the DOM.

### `async`
```html
<script src="app.js" async></script>
```
The browser downloads the script while parsing HTML and executes it **as soon as** it is downloaded. The execution order of multiple async scripts is not guaranteed.

### `type="module"`
```html
<script type="module" src="app.js"></script>
```
This tells the browser that the JavaScript file is an ES module. It allows us to use:
```javascript
import something from "./something.js";
// and
export default something;
```

---

## Project Assignment

### 1. Initialize NPM
Open the terminal inside your existing project folder and run:
```bash
npm init -y
```
This creates `package.json`.

### 2. Install React and React DOM
Run:
```bash
npm install react react-dom
```
This installs React and React DOM as project dependencies.

### 3. Remove React CDN Links
If your `index.html` contains React CDN links, remove them:
```html
<!-- REMOVE THESE -->
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
```
Instead, React will be installed through NPM and imported into our JavaScript files:
```javascript
import React from "react";
import ReactDOM from "react-dom/client";
```

### 4. Install Parcel
Install Parcel as a development dependency:
```bash
npm install --save-dev parcel
```
Parcel will now be added to `devDependencies` in `package.json`.

### 5. Ignite the App with Parcel
Run:
```bash
npx parcel index.html
```
Parcel will start a development server. You can then open the local URL shown in the terminal, usually something like: `http://localhost:1234`

### 6. Add `start` and `build` Scripts
Add the following scripts to `package.json`:
```json
"scripts": {
  "start": "parcel index.html",
  "build": "parcel build index.html"
}
```
Now we can start the application using `npm start` and create a production build using `npm run build`.

### 7. Add `.gitignore`
Create a file named `.gitignore` and add:
```text
node_modules/
.parcel-cache/
dist/
.env
```
This prevents these files and folders from being tracked by Git.

### 8. Add Browserslist
Add the following to `package.json`:
```json
"browserslist": [
  "last 2 versions",
  "not dead",
  "not ie 11"
]
```
Your final `package.json` can look similar to:
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "start": "parcel index.html",
    "build": "parcel build index.html"
  },
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "parcel": "^2.15.0"
  },
  "browserslist": [
    "last 2 versions",
    "not dead",
    "not ie 11"
  ]
}
```
*Note: The package versions in your project may be different. Use the versions installed by your NPM command instead of manually changing them.*

### 9. Example `index.html`
After removing the React CDN links, your `index.html` can look like:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My React App</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="./App.js"></script>
</body>
</html>
```

### 10. Example `App.js`
```javascript
import React from "react";
import ReactDOM from "react-dom/client";

const App = () => {
  return (
    <h1>Hello React!</h1>
  );
};

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<App />);
```

### 11. Build a Production Version
Run:
```bash
npm run build
```
This runs `parcel build index.html`. Parcel will create an optimized production build inside the `dist/` folder.

---

## Final Project Structure
After completing the assignment, your project may look like this:
```text
my-app/
├── .gitignore
├── index.html
├── App.js
├── package.json
├── package-lock.json
├── node_modules/
├── .parcel-cache/
└── dist/
```

### Files to Commit to Git
- `.gitignore`
- `index.html`
- `App.js`
- `package.json`
- `package-lock.json`

### Files/Folders to Ignore
- `node_modules/`
- `.parcel-cache/`
- `dist/`
- `.env`

---

## Important Commands to Remember
```bash
# Initialize NPM
npm init -y

# Install React
npm install react react-dom

# Install Parcel
npm install --save-dev parcel

# Start Parcel
npx parcel index.html

# Start the application
npm start

# Create production build
npm run build
```

---

## Quick Summary

**The overall flow is:**
1. **NPM** → Manages packages
2. **React + React DOM** → Build the UI
3. **Parcel** → Bundles and optimizes the application
4. **Browserslist** → Defines browser support
5. **`npm run build`** → Production-ready application

**Main concepts to remember:**
- **NPM** → manages packages.
- **npx** → executes packages/commands.
- **React** → helps us build the UI.
- **Parcel** → bundles and builds our application.
- **`.parcel-cache`** → stores Parcel's cache.
- **Tree shaking** → removes unused code.
- **HMR** → updates changes during development without a full reload.
- **`package.json`** → project configuration and dependency requirements.
- **`package-lock.json`** → exact installed dependency versions.
- **`node_modules`** → installed packages.
- **`dist`** → production build output.
- **`.gitignore`** → tells Git what not to track.
- **Browserslist** → defines supported browsers.
