<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,35:312e81,70:2563eb,100:06b6d4&height=220&section=header&text=React.js%20Learning%20Lab&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Learn%20%E2%80%A2%20Build%20%E2%80%A2%20Understand%20%E2%80%A2%20Repeat&descAlignY=59&descSize=17" width="100%" alt="React.js Learning Lab banner"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=700&lines=Building+my+React.js+foundations;From+JSX+and+Props+to+Hooks+and+State;Learning+by+writing+and+experimenting+with+code" alt="Animated typing introduction"/>
</a>

<br/>

<img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 18"/>
<img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
<img src="https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
<img src="https://img.shields.io/badge/Status-Learning-22C55E?style=for-the-badge" alt="Learning"/>

<br/><br/>

**A hands-on repository documenting my journey of learning React.js through small examples, exercises, forms, state-driven components, and mini applications.**

[Explore the code](https://github.com/Kunalgawand03/React-JS) · [Report an issue](https://github.com/Kunalgawand03/React-JS/issues)

</div>

---

## ✨ About this repository

This repository is my practical workspace for understanding the fundamentals of **React.js**. Instead of keeping concepts only in notes, I practise them through small components and focused examples.

The code currently covers:

- Creating React applications with **Vite**.
- Writing UI with **JSX** and reusable functional components.
- Passing data through **props**, including default prop values.
- Rendering lists and applying conditional and dynamic styling.
- Handling browser events and form submissions.
- Managing component data with the **`useState`** Hook.
- Working with controlled form inputs and object/array state.
- Running side effects with **`useEffect`**.
- Fetching data from an external API.
- Building interactive examples such as a counter, like button, Ludo move tracker, to-do list, and lottery ticket generator.

> **Repository scope:** This README documents concepts and examples found in the uploaded source code. It does not claim that every topic in the broader React ecosystem has already been covered.

## 🧊 Learning map

<div align="center">

| Stage | Focus | Practice in this repository |
|:--:|---|---|
| 01 | React foundations | Vite setup, entry point, JSX, fragments |
| 02 | Components & data | Functional components, props, default values |
| 03 | UI rendering | Lists, `map()`, conditional rendering, inline styles |
| 04 | User interaction | Click, double-click, mouse-over, form submit |
| 05 | State | `useState`, counters, toggles, object and array updates |
| 06 | Forms | Controlled inputs, `onChange`, form state, submit handling |
| 07 | Effects & APIs | `useEffect`, dependency array, `fetch`, async/await |
| 08 | Mini applications | To-do list, lottery, Ludo board, like button |

</div>

## 🧠 Concepts explored

<details open>
<summary><strong>01 · React setup, JSX & rendering</strong></summary>

- React 18 application setup using Vite.
- `index.html` root element and `src/main.jsx` entry point.
- `ReactDOM.createRoot()` and rendering the root component.
- `React.StrictMode`.
- JSX expressions using curly braces.
- Returning multiple elements with React Fragments (`<>...</>`).
- Importing CSS and JavaScript modules.

**Where to look:** `basic-react-app/src/main.jsx`, `basic-react-app/src/App.jsx`, and the `main.jsx` files in the other projects.
</details>

<details>
<summary><strong>02 · Functional components & props</strong></summary>

- Creating and exporting reusable functional components.
- Importing components into a parent component.
- Passing values from parent to child using props.
- Destructuring props in function parameters.
- Providing default values to props.
- Reusing one component with different data.

**Examples:**
- `Product` receives `title` and `price`.
- `Activity1` receives `userName` and `textColor`.
- `Amazoncard` receives product details such as title, image, description, and prices.
</details>

<details>
<summary><strong>03 · JSX expressions, lists & conditional UI</strong></summary>

- Embedding JavaScript expressions inside JSX.
- Calling string methods and performing expressions in JSX.
- Rendering arrays with JavaScript `map()`.
- Rendering child components from mapped data.
- Supplying a `key` when rendering dynamic list items.
- Conditional rendering with ternary expressions and `&&`.
- Applying dynamic inline styles using JavaScript objects.

**Examples:** `Product.jsx`, `Amazoncard.jsx`, `Ticket.jsx`, and `TodoList.jsx`.
</details>

<details>
<summary><strong>04 · Events & event handling</strong></summary>

- Handling `onClick`, `onDoubleClick`, and `onMouseOver`.
- Passing event-handler functions to JSX elements.
- Receiving and inspecting the event object.
- Handling form submission with `onSubmit`.
- Calling `event.preventDefault()` to prevent the browser's default form submission.

**Examples:** `basic-react-app/Activity/src/Button.jsx` and `basic-react-app/Activity/src/Form.jsx`.
</details>

<details>
<summary><strong>05 · State management with useState</strong></summary>

- Declaring state with `useState(initialValue)`.
- Updating state through its setter function.
- Understanding that state updates trigger a re-render.
- Using a function as a lazy initial-state initializer (`useState(init)`).
- Updating state using the previous-state callback form.
- Updating objects immutably with the spread operator.
- Updating arrays by creating new arrays.
- Managing multiple state variables in one component.
- Toggling boolean state and deriving UI from state.

**Examples:** `Counter.jsx`, `LikeButton.jsx`, and `LudoBoard.jsx`.
</details>

<details>
<summary><strong>06 · Forms & controlled components</strong></summary>

- Reading input values through `event.target.value`.
- Connecting input values to React state.
- Using `value` and `onChange` for controlled inputs.
- Handling multiple fields with one change handler.
- Using `event.target.name` to identify the field being updated.
- Storing form values in an object.
- Handling text, textarea, and number inputs.
- Submitting forms and resetting form state.

**Examples:** `react-form/src/Form.jsx` and `react-form/src/CommentsForm.jsx`.
</details>

<details>
<summary><strong>07 · useEffect & API requests</strong></summary>

- Using `useEffect` to run side-effect logic.
- Understanding the dependency array.
- Running an effect after the initial render with an empty dependency array.
- Re-running an effect when a specified state value changes.
- Making asynchronous requests with `fetch()`.
- Converting a response to JSON with `response.json()`.
- Using `async`/`await` and storing API data in state.

**Example:** `react-form/src/Joker.jsx` fetches a random joke from the Official Joke API and provides a button to request another joke.

</details>

<details>
<summary><strong>08 · Reusable UI, helper functions & component composition</strong></summary>

- Splitting UI into smaller components.
- Passing data through multiple component levels.
- Separating helper logic from UI components.
- Exporting and importing named helper functions.
- Using a logical component to manage state and a presentational component to display data.

**Examples:** `Lottery.jsx`, `Ticket.jsx`, `TicketNum.jsx`, and `helper.js`.
</details>

## 🚀 Mini applications & exercises

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛍️ Product cards</h3>
      <p>Reusable product UI driven by props, with price-based conditional content and dynamic styling.</p>
      <code>basic-react-app/src/Product.jsx</code>
    </td>
    <td width="50%" valign="top">
      <h3>🧩 Component activities</h3>
      <p>Small exercises for passing a user name and text color into a component, plus rendering product examples.</p>
      <code>basic-react-app/src/Activity1.jsx</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📝 React forms</h3>
      <p>Form fields managed through state, including username, remarks, rating, and submit handling.</p>
      <code>react-form/src/CommentsForm.jsx</code>
    </td>
    <td width="50%" valign="top">
      <h3>🔢 Counter & like button</h3>
      <p>State-driven counters, boolean toggling, and UI changes based on the current state.</p>
      <code>react-state-class/src/Counter.jsx</code><br/>
      <code>react-state-class/src/LikeButton.jsx</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎲 Ludo move tracker</h3>
      <p>Tracks blue, red, yellow, and green moves using object state and immutable updates.</p>
      <code>react-state-class/src/LudoBoard.jsx</code>
    </td>
    <td width="50%" valign="top">
      <h3>✅ To-do list</h3>
      <p>Adds tasks, assigns UUIDs, renders tasks dynamically, deletes tasks, and marks tasks as done.</p>
      <code>react-state-class/src/TodoList.jsx</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎟️ Lottery ticket generator</h3>
      <p>Generates random ticket numbers, calculates their sum, checks a winning condition, and composes reusable ticket components.</p>
      <code>react-state-class/src/Lottery.jsx</code>
    </td>
    <td width="50%" valign="top">
      <h3>😂 Random joke fetcher</h3>
      <p>Fetches a joke from an external API on initial render and when the user requests a new joke.</p>
      <code>react-form/src/Joker.jsx</code>
    </td>
  </tr>
</table>

## 🗂️ Repository structure

```text
React-JS/
│
├── basic-react-app/
│   ├── src/
│   │   ├── Activity1.jsx
│   │   ├── App.jsx
│   │   ├── Product.jsx
│   │   ├── Title.jsx
│   │   ├── App.css
│   │   ├── Product.css
│   │   └── main.jsx
│   │
│   └── Activity/
│       ├── src/
│       │   ├── Amazoncard.jsx
│       │   ├── Button.jsx
│       │   ├── Form.jsx
│       │   ├── App.jsx
│       │   ├── js/
│       │   └── scss/
│       └── package.json
│
├── react-form/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── Form.jsx
│   │   ├── CommentsForm.jsx
│   │   ├── Counter.jsx
│   │   ├── Joker.jsx
│   │   └── main.jsx
│   └── package.json
│
├── react-state-class/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── Counter.jsx
│   │   ├── LikeButton.jsx
│   │   ├── LudoBoard.jsx
│   │   ├── TodoList.jsx
│   │   ├── Lottery.jsx
│   │   ├── Ticket.jsx
│   │   ├── TicketNum.jsx
│   │   ├── helper.js
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

## ⚙️ Getting started

Each main folder is a separate Vite application and has its own `package.json`. Run the project you want to explore from that folder.

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- npm (included with Node.js)
- A code editor such as [Visual Studio Code](https://code.visualstudio.com/)

### 1. Clone the repository

```bash
git clone https://github.com/Kunalgawand03/React-JS.git
cd React-JS
```

### 2. Choose an application

For example, to run the state practice project:

```bash
cd react-state-class
```

Or choose:

```bash
cd ../basic-react-app
```

```bash
cd ../react-form
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL printed in your terminal (Vite commonly uses `http://localhost:5173`).

### Available scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |

> Run these commands inside the selected application's folder. The nested `basic-react-app/Activity` folder is also a separate Vite project.

## 🧰 Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=react,js,html,css,vite,npm,git,github,vscode&perline=5" alt="React, JavaScript, HTML, CSS, Vite, npm, Git, GitHub and VS Code icons"/>

</div>

| Technology | How it is used |
|---|---|
| React 18 | Building component-based user interfaces |
| JavaScript (ES modules) | Component logic, events, arrays, functions, and async code |
| JSX | Writing UI markup inside JavaScript |
| HTML & CSS | Application structure and styling |
| Vite 5 | Development server and build tooling |
| npm | Dependency installation and project scripts |
| UUID | Generating unique IDs for to-do items |
| Bootstrap 5 & Sass | Included in the nested `basic-react-app/Activity` project |

## 🧭 Learning progress & next steps

This repository is a work in progress. The checklist below distinguishes the concepts already represented in the source code from possible next topics.

### Practised in the current code

- [x] Vite + React project setup
- [x] JSX and functional components
- [x] Props and default prop values
- [x] Fragments and JavaScript expressions
- [x] List rendering and keys
- [x] Conditional rendering and dynamic styles
- [x] Event handling
- [x] `useState` and state updates
- [x] Object and array state updates
- [x] Controlled form inputs
- [x] `useEffect` and dependencies
- [x] Fetch API with async/await
- [x] Component composition and helper functions
- [x] Small interactive applications

### Potential topics to add next

- [ ] `useRef` and DOM references
- [ ] `useContext` and Context API
- [ ] `useReducer`
- [ ] Custom Hooks
- [ ] React Router and dynamic routes
- [ ] API loading and error states
- [ ] Data sharing and state management patterns
- [ ] Form validation
- [ ] Performance basics: `memo`, `useMemo`, and `useCallback`
- [ ] Testing React components
- [ ] TypeScript with React

## 🎯 Purpose

The goal of this repository is to build a strong practical foundation in React.js by:

1. Understanding each concept with a small example.
2. Writing the code instead of only reading theory.
3. Breaking interfaces into reusable components.
4. Learning how data moves through props and state.
5. Practising user interactions and API-driven UI.
6. Gradually moving towards larger React applications.

## 🤝 Contributions & feedback

This is primarily a personal learning repository, but suggestions, corrections, and learning resources are welcome.

- Open an [issue](https://github.com/Kunalgawand03/React-JS/issues) for suggestions or corrections.
- Fork the repository if you want to experiment with the examples.
- Feel free to use the code as a reference while learning React.

## 👨‍💻 Author

<div align="center">

### Kunal Gawand

**React.js Learner | MERN Stack Developer | Software Development Enthusiast**

<a href="https://github.com/Kunalgawand03">
  <img src="https://img.shields.io/badge/GitHub-Kunalgawand03-181717?style=for-the-badge&logo=github" alt="GitHub profile"/>
</a>

<br/><br/>

<a href="https://github.com/Kunalgawand03">
  <img src="https://github-readme-stats.vercel.app/api?username=Kunalgawand03&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" height="160" alt="GitHub statistics"/>
</a>
<a href="https://github.com/Kunalgawand03">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kunalgawand03&layout=compact&theme=tokyonight&hide_border=true" height="160" alt="Most used languages"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:2563eb,100:312e81&height=110&section=footer" width="100%" alt="Decorative footer"/>

**“Learning by building, one component at a time.”** ⚛️

</div>
