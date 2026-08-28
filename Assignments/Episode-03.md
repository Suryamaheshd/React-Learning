# Chapter 03 - Laying the Foundation

### Topics

- JSX
- React.createElement vs JSX
- Benefits of JSX
- Behind the scenes of JSX
- Babel & parcel role in JSX
- Components
- Functional Components
  - Composing Components

## Assignment

- What is JSX ?
  - JSX is the combination of the Javascript and HTML, but it's not a HTML it's likely to a HTML

- Superpowers of JSX ?
- JSX (JavaScript XML) looks like HTML, but it is actually a syntax extension for JavaScript. Its "superpowers" come from seamlessly blending the visual structure of HTML with the logic of JavaScript.

Here are the core superpowers of JSX:

### 1. Embedding JavaScript Expressions `{}`

You can write **any valid JavaScript expression** directly inside your HTML-like structure by wrapping it in curly braces `{}`.

- **Variables:** `<h1>Hello, {name}!</h1>`
- **Math:** `<p>Total: {price * quantity}</p>`
- **Function calls:** `<p>Today is {new Date().toLocaleDateString()}</p>`
- **Ternary operators:** `{isLoggedIn ? <LogoutBtn /> : <LoginBtn />}`
  _(Note: You can only use **expressions** that return a value, not statements like `if/else` or `for` loops directly inside `{}`)._

### 2. Built-in XSS Protection (Security)

JSX automatically **escapes** any values embedded in it before rendering them. If a user tries to inject malicious HTML or JavaScript (Cross-Site Scripting), React safely renders it as plain text.

```jsx
// If userInput contains "<script>alert('hack')</script>",
// React will safely display it as raw text, not execute it.
const element = <h1>{userInput}</h1>;
```

### 3. Component Composition

You can use your own custom React components exactly like native HTML tags. This makes building complex UIs incredibly intuitive.

```jsx
// Using native HTML
<h1>Hello</h1>

// Using custom components
<Header />
<Navbar user={currentUser} />
```

### 4. Ultimate Readability (Developer Experience)

Without JSX, creating UI elements requires verbose `React.createElement()` calls. JSX acts as "syntactic sugar" that makes the code highly readable and maintainable.

```jsx
// What you write (JSX)
const heading = <h1 className="title">Hello World</h1>;

// What the browser actually gets (Compiled JS)
const heading = React.createElement(
  "h1",
  { className: "title" },
  "Hello World",
);
```

### 5. HTML Attributes with a Twist (camelCase)

JSX allows you to use JavaScript-friendly naming conventions for HTML attributes. Because `class` and `for` are reserved words in JS, JSX uses `className` and `htmlFor`. Inline styles also take JavaScript objects instead of strings.

```jsx
<div className="container" style={{ color: "red", fontSize: "16px" }}>
  <label htmlFor="name">Name:</label>
</div>
```

**In Summary:** JSX gives you the **readability of HTML**, the **power of JavaScript**, and **built-in security**, all compiled into highly optimized code by tools like Babel or Parcel.

- Role of type attribute in script tag? What options can I use there?

- The `type` attribute tells the browser the **MIME type** of the content, instructing it on how to interpret or execute the code.

  ### Most Common Options:
  - **(Omitted)** or `text/javascript`: **Standard JS.** Executes immediately. _(Default behavior)_
  - `module`: **ES Module.** Allows `import`/`export` syntax. Executes after HTML parses (deferred).
  - `application/json`: **Raw Data.** Stores JSON for JS to read later. _Not executed as code._
  - `application/ld+json`: **SEO Data.** Structured data for search engines (like Google). _Not executed._
  - `importmap`: **Module Mapping.** Maps module names to URLs without needing a bundler.

  ### Deprecated (Do Not Use):
  - Avoid legacy types like `text/ecmascript`, `text/jscript`, or `text/vbscript`.

  **Rule of Thumb:** Leave it blank for standard JS, use `module` for modern React/frontend apps, and use `application/json` for embedding raw data.

- ```JSX
    {TitleComponent} vs {<TitleComponent/>} vs
    {<TitleComponent></TitleComponent>} in JSX
  ```

  - **`{TitleComponent}`**: The raw JavaScript function. ❌ Does not render UI (causes an error if used as a child).
  - **`{<TitleComponent/>}`**: Renders the component. ✅ Works, but the `{}` are redundant. Just use `<TitleComponent />`.
  - **`{<TitleComponent></TitleComponent>}`**: Renders the component (can hold children). ✅ Works, but the `{}` are redundant. Just use `<TitleComponent>...</TitleComponent>`.

  **💡 Rule of Thumb:** Drop the `{}` when rendering components directly in JSX.

## Coding Assignment

- Create a Nested header Element using React.createElement(h1,h2,h3 inside a
  div with class “title”)
  - Create the same element using JSX
  - Create a functional component of the same with JSX
  - Pass attributes into the tag in JSX
  - Composition of Component(Add a component inside another)
  - {TitleComponent} vs {<TitleComponent/>} vs
    {<TitleComponent></TitleComponent>} in JSX

- Solution:

  ```jsx
  const user = {
    name: "John Doe",
    age: 30,
    location: "New York",
    avatar: "https://via.placeholder.com/150",
  };

  // Pass attributes into the tag in JSX
  const TitleElement = () => (
    <div className="title">
      <h1 id="heading">I am h1 tag</h1>
      <img src={user.avatar} alt="User Avatar" />
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
      <p>Location: {user.location}</p>
      <h2>I am h2 tag</h2>
      <h3>I am h3 tag</h3>
    </div>
  );

  const DivElement = () => (
    <div className="title">{<TitleElement></TitleElement>}</div>
  );
  const root = ReactDOM.createRoot(document.getElementById("root"));
  root.render(<DivElement />);
  const user = {
    name: "John Doe",
    age: 30,
    location: "New York",
    avatar: "https://via.placeholder.com/150",
  };

  // Pass attributes into the tag in JSX
  const TitleElement = () => (
    <div className="title">
      <h1 id="heading">I am h1 tag</h1>
      <img src={user.avatar} alt="User Avatar" />
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
      <p>Location: {user.location}</p>
      <h2>I am h2 tag</h2>
      <h3>I am h3 tag</h3>
    </div>
  );

  const DivElement = () => (
    <div className="title">{<TitleElement></TitleElement>}</div>
  );
  const root = ReactDOM.createRoot(document.getElementById("root"));
  root.render(<DivElement />);
  ```

Create a Header Component from scratch using Functional Components with
JSX
○ Add a Logo on left
○ Add a search bar in middle
○ Add User icon on right
○ Add CSS to make it look nice

```css
/* 1. Parent handles the Left-Center-Right layout */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background-color: #f8f8f8;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
.logo-container {
  display: flex;
  align-items: center;
  /* Remove any default margins/padding that might push it */
  margin: 0;
  padding: 0;
}

/* Control the exact size here to prevent extra space */
.logo-container svg {
  width: 100px; /* Adjust this number to make it bigger/smaller */
  height: auto; /* Maintains the correct 88:40 aspect ratio */
  display: block; /* Removes any inline-element bottom spacing */
}

/* 2. Groups input and button neatly */
.search-container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
}

.search-container input {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.search-container button {
  padding: 8px 16px;
  background-color: #ff5200;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

/* 3. Removed invalid 'justify-content: right' */
.user-icon {
  font-size: 24px;
  color: #333;
  cursor: pointer;
}
```

```jsx
const HeaderComponent = () => (
  <header className="header">
    {" "}
    {/* 2. Simplified wrapper */}
    <div className="logo-container">
      <svg viewBox="0 0 88 40" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path
          d="M82.0003 26.0004H72.0003V20.0004C72.0003 18.0228 71.4135 16.0892 70.3148 14.4448C69.2161 12.8005 67.6545 11.5181 65.8275 10.7612C64.0004 10.0045 61.9887 9.80711 60.0492 10.1928C58.1098 10.5788 56.3273 11.531 54.929 12.9292C53.5308 14.3275 52.5786 16.1098 52.1927 18.0493C51.807 19.9889 52.0043 22.0005 52.7611 23.8276C53.5179 25.6546 54.8004 27.2162 56.4447 28.3149C58.0889 29.4135 60.0228 30.0003 62.0003 30.0004H88.0003V40.0005H62.0003C58.045 40.0003 54.1778 38.8268 50.889 36.6294C47.6003 34.4318 45.0365 31.308 43.5228 27.6538C42.3795 24.8935 42.4591 21.5644 40.8206 19.1118C40.0516 17.9608 38.9579 17.0635 37.679 16.5337C36.4003 16.0041 34.9926 15.8653 33.6351 16.1352C32.2775 16.4054 31.0289 17.0715 30.0501 18.0503C29.0714 19.0291 28.4052 20.2776 28.1351 21.6352C27.8652 22.9928 28.0038 24.4003 28.5335 25.6792C29.0633 26.958 29.9607 28.0517 31.1117 28.8208C32.2625 29.5896 33.6162 30.0003 35.0003 30.0004H40.1849C42.0341 34.0344 44.9682 37.4838 48.6673 39.9555C48.6899 39.9706 48.713 39.9854 48.7357 40.0005H35.0003C31.6384 40.0003 28.3514 39.0029 25.556 37.1352C22.7606 35.2673 20.581 32.6124 19.2943 29.5063C18.5015 27.5924 18.4292 25.4273 17.3265 23.7768C16.8871 23.1194 16.2611 22.6068 15.5306 22.3042C14.8 22.0017 13.9956 21.9224 13.2201 22.0766C12.4444 22.231 11.7315 22.6122 11.1722 23.1713C10.6129 23.7306 10.2319 24.4435 10.0775 25.2192C9.9232 25.9948 10.0026 26.7991 10.305 27.5297C10.6077 28.2604 11.1202 28.8862 11.7777 29.3256C12.4353 29.765 13.2094 29.9994 14.0003 29.9995L15.2054 30.0004C15.3285 30.3485 15.4582 30.6953 15.5999 31.0376C17.0866 34.6261 19.5378 37.7267 22.6732 40.0005H14.0003C11.2316 40.0004 8.52413 39.1783 6.22201 37.6401C3.92009 36.1018 2.12528 33.9147 1.06576 31.3569C0.00638986 28.7989 -0.271259 25.9835 0.268881 23.268C0.809149 20.5525 2.14312 18.0579 4.10091 16.1001C6.05872 14.1424 8.55341 12.8082 11.2689 12.268C13.9842 11.728 16.7999 12.0056 19.3577 13.0649C19.8353 13.2627 20.3004 13.4872 20.7503 13.7348C21.393 12.7466 22.1381 11.8217 22.9798 10.9799C25.3571 8.60271 28.3866 6.98262 31.6839 6.32662C34.9813 5.67086 38.4001 6.0079 41.5062 7.29439C42.7854 7.82432 43.9875 8.50735 45.0902 9.32076C45.8774 8.07379 46.8044 6.9113 47.8577 5.85787C50.6546 3.06108 54.2197 1.15697 58.099 0.385214C61.9781 -0.38625 65.9995 0.00946128 69.6536 1.52291C73.3079 3.03664 76.4317 5.60037 78.6292 8.88912C80.8267 12.178 82.0003 16.0449 82.0003 20.0004V26.0004Z"
          fill="#206EE3"
        />
        <path
          d="M88.0006 3C88.0006 4.65685 86.6575 6 85.0006 6C83.3438 6 82.0006 4.65685 82.0006 3C82.0006 1.34315 83.3438 0 85.0006 0C86.6575 0 88.0006 1.34315 88.0006 3Z"
          fill="#206EE3"
        />
      </svg>
    </div>
    <div className="search-container">
      <input type="text" placeholder="Search..." />
      <button>Search</button>
    </div>
    <div className="user-icon">
      <FaUser />
    </div>
  </header>
);

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<HeaderComponent />);
```
