# Frontend Development Journal

This journal captures **core frontend concepts** in a structured, easy-to-review format.

---

## 1️⃣ Client

**What it is:**
The client is the user’s side of the app.

**Examples:**

* Browser (Chrome, Firefox, Safari)
* Mobile app
* Desktop app (Electron)

**Responsibilities:**

* Renders UI
* Handles user interactions
* Sends requests to the server
* Receives responses

**What it does NOT do:**

* ❌ Store sensitive data
* ❌ Make business decisions
* ❌ Directly talk to the database

**Mental model:**

> Client = Display + Interaction

---

## 2️⃣ Server

**What it is:**
The server is a machine running backend code.

**Examples:**

* Node.js server
* Java Spring server
* Python Django server

**Responsibilities:**

* Handles requests
* Runs business logic
* Talks to the database
* Sends responses to client

**Mental model:**

> Server = Brain

---

## 3️⃣ Browser

**What it is:**
The browser is the runtime environment for frontend code.

**Responsibilities:**

* Parse HTML → DOM
* Parse CSS → CSSOM
* Execute JavaScript
* Handle network requests
* Manage storage

**Key browser parts:**

* Rendering Engine – Draws UI
* JavaScript Engine – Executes JS (V8, SpiderMonkey)
* Web APIs – Fetch, LocalStorage, Timers

---

## 4️⃣ HTML (Structure)

**What it is:**
HTML defines the structure of the page.

**Example:**

```html
<button>Login</button>
```

**Key concepts:**

* Elements
* Attributes
* Semantic HTML (`header`, `main`, `footer`)
* Accessibility (a11y)

**Mental model:**

> HTML = Skeleton

---

## 5️⃣ CSS (Presentation)

**What it is:**
CSS defines how things look.

**Responsibilities:**

* Layout
* Colors
* Fonts
* Animations
* Responsive design

**Core concepts:**

* Box Model – Everything in CSS is a box
* Specificity
* Cascade
* Positioning
* Media Queries

**Mental model:**

> CSS = Skin & Clothing

---

## 6️⃣ JavaScript (Behavior)

**What it is:**
JavaScript controls behavior and logic on the page.

**Responsibilities:**

* Handle events
* Modify DOM
* Fetch data
* Manage state

**Example:**

```js
button.addEventListener("click", login)
```

**Key concepts:**

* Execution Context
* Call Stack
* Event Loop
* Async/Await
* Closures

**Mental model:**

> JavaScript = Muscles & Nervous System

---

## 7️⃣ DOM (Document Object Model)

**What it is:**
The DOM is a JavaScript representation of HTML.

**Why it exists:**
JS cannot directly manipulate HTML text — it needs an object model.

**Example:**

```js
document.querySelector("button").innerText = "Loading..."
```

**Important notes:**

* DOM manipulation is expensive
* Virtual DOM exists to optimize this
