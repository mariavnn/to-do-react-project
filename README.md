# ✅ To-Do App – React

A task manager built with React that lets you create, search, complete and delete tasks, with a visual progress dashboard. Tasks are saved in the browser, so they are still there when you come back.

## ✨ Features
- **Create tasks** from a modal form.
- **Complete and delete** tasks.
- **Search** tasks in real time.
- **Progress dashboard:** donut chart with completed vs. on-going tasks, plus counters for total, on-going and completed.
- **Persistence** with `localStorage` through a custom hook.
- **UI states** for loading, error and empty list.

## 🧠 How it works
- **Global state with Context API:** `TodoProvider` centralizes the tasks, search value, modal state and actions (`addTodo`, `completeTodo`, `deleteTodo`), so components consume only what they need with `useContext` instead of passing props down several levels.
- **Custom hook `useLocalStorage`:** reads and saves tasks in `localStorage` and exposes `loading` and `error` states, simulating an asynchronous data source.
- **Reusable components:** each UI piece (search bar, task item, counter, chart, status buttons, modal) lives in its own folder with its styles.

## 🛠️ Tech stack
- React 18 (Hooks, Context API)
- Vite
- react-donut-chart · react-icons
- ESLint
- CSS

## 📁 Project structure
```
src/
├── main/
│   ├── App.jsx
│   ├── Context/AppContext.jsx      # Global state and actions
│   ├── hooks/useLocalStorage.jsx   # Persistence custom hook
│   ├── UI/AppUI.jsx                # Main layout
│   └── shared/components/          # Loading, Error, EmptyTodos, Modal
└── components/                     # Search bar, to-do item, counter, chart, form, buttons
```

## 🚀 Run locally
```bash
git clone https://github.com/mariavnn/to-do-react-project.git
cd to-do-react-project
npm install
npm run dev
```
Then open the URL shown in the terminal (usually http://localhost:5173).

## 📚 What I learned
- Managing global state with React Context instead of prop drilling.
- Creating custom hooks to separate logic from UI.
- Handling loading, error and empty states for a better user experience.
- Organizing a React project into reusable components.

## 👩‍💻 Author
**Victoria Nieto** – [GitHub](https://github.com/mariavnn) · [LinkedIn](https://www.linkedin.com/in/victoria-nieto-859aa3289)
