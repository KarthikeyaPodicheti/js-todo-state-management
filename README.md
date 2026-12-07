# To-Do List

Task 3 of the internship: a client-side to-do list with no framework, built to
practise DOM manipulation, event delegation and browser storage.

**Live demo:** https://karthikeyapodicheti.github.io/js-todo-state-management/

## Features

- Add a task; blank and whitespace-only input is rejected
- Mark a task complete
- Edit a task's text in place; empty edits revert
- Delete a single task
- Filters for All, Active and Completed, with a live count of what is left
- Tasks persist across reloads in `localStorage`

## How it works

The task array is the only state. Nothing is read back out of the DOM.

```js
var tasks = loadTasks();   // [{ id, text, completed }]
```

Every mutation changes the array, calls `saveTasks()`, then `render()`. The
render step rebuilds the list from whatever is in the array, so the DOM can
never drift out of sync with the data.

Event handling is delegated. There is one `change` listener and one `click`
listener on the list container rather than a listener per row, which is what
lets newly rendered tasks work without rebinding anything.

Task ids come from `Date.now()`. That is fine for one user on one device; it
would collide under sync.

## Files

| File | Contents |
|---|---|
| `index.html` | Form, filter buttons, empty list container |
| `style.css` | Layout and states |
| `script.js` | State, storage, rendering, event handling |

## Running it

Open `index.html`. No install, no server, no build.