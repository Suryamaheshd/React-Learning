# 🧠 THEORY

## 1. What is Emmet?

**Emmet** is a shortcut tool in code editors (like Visual Studio Code) that helps you write HTML/CSS faster.

👉 Example:

```
ul>li*3
```

⬇️ becomes

```
<ul>
  <li></li>
  <li></li>
  <li></li>
</ul>
```

---

## 2. Difference between Library and Framework

| Library              | Framework                   |
| -------------------- | --------------------------- |
| You control the flow | Framework controls the flow |
| You call it          | It calls you                |
| Example: React       | Example: Angular            |

👉 Simple:

* Library = tool 🛠️
* Framework = full system 🏗️

---

## 3. What is CDN? Why use it?

**CDN (Content Delivery Network)** = servers around the world that deliver files fast 🌍

Example: Cloudflare

👉 Why use it?

* Faster loading ⚡
* No need to install locally
* Easy to use (just add a link)

---

## 4. Why is React called React?

Because it **reacts to changes in data** and updates the UI automatically.

👉 When data changes → UI updates
That’s why it’s called **React**.

---

## 5. What is `crossorigin` in script tag?

Think of it like a **permission tag** 🔐

```html
<script src="..." crossorigin></script>
```

👉 It tells the browser:

* “This script is coming from another website (cross-origin)”
* Handle security + error reporting properly

---

## 6. Difference between React and ReactDOM

| React            | ReactDOM                 |
| ---------------- | ------------------------ |
| Core library     | Works with browser DOM   |
| Creates elements | Renders elements to page |

👉 Example:

* React → builds UI
* ReactDOM → shows UI in browser

---

## 7. react.development.js vs react.production.js

| Development       | Production        |
| ----------------- | ----------------- |
| Large file        | Small file        |
| Has warnings      | No warnings       |
| Slow              | Fast              |
| Used while coding | Used in real apps |

---

## 8. What is async and defer?

Both are used in `<script>` tags.

### async ⚡

* Loads script **in parallel**
* Executes immediately when ready
* Order is NOT guaranteed

### defer ⏳

* Loads script in parallel
* Executes **after HTML is loaded**
* Keeps order

👉 Simple:

* async = fast but messy
* defer = fast and organized

---

# 💻 CODING TASKS

## 1. Setup tools

Install:

* Code editor → Visual Studio Code
* Browser → Google Chrome

### Chrome Extensions:

* React Developer Tools
* Live Server

---

## 2. Create a Git Repo

Use GitHub:

```bash
git init
git add .
git commit -m "first commit"
git remote add origin <repo-link>
git push origin main
```

---

## 3. Hello World Programs

---

### ✅ (A) Using HTML

```html
<!DOCTYPE html>
<html>
<head>
  <title>Hello</title>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

---

### ✅ (B) Using JS DOM

```html
<!DOCTYPE html>
<html>
<body>
  <div id="root"></div>

  <script>
    const heading = document.createElement("h1");
    heading.innerHTML = "Hello World from JS";

    document.getElementById("root").appendChild(heading);
  </script>
</body>
</html>
```

---

### ✅ (C) Using React (CDN)

```html
<!DOCTYPE html>
<html>
<body>
  <div id="root"></div>

  <!-- React CDN -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>

  <script>
    const root = ReactDOM.createRoot(document.getElementById("root"));

    const element = React.createElement(
      "div",
      {},
      [
        React.createElement("h1", {}, "Hello from React"),
        React.createElement("h2", {}, "Nested Element")
      ]
    );

    root.render(element);
  </script>
</body>
</html>
```

---

## 4. Push to GitHub

Push:

* Theory notes 📘
* Code files 💻

---

## 5. Learn Arrow Functions

Example:

```js
const greet = () => {
  console.log("Hello");
};
```
