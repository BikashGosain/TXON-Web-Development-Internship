# TXON Internship - Task 03: Dynamic To-Do List Application (CRUD)

A task management application created as **Task 03** of the TXON Internship Program. It allows users to create, view, edit, complete, filter, and delete tasks. Tasks are saved in the browser using LocalStorage.

## Built With

- HTML5
- Tailwind CSS (loaded through the Tailwind CDN)
- JavaScript
- Browser LocalStorage

## Features

- Create new tasks
- Display saved tasks
- Edit task descriptions
- Mark tasks as completed or active
- Delete individual tasks
- Filter tasks by All, Active, and Completed
- Display total, active, and completed task counts
- Clear all completed tasks
- Persist tasks across page reloads using LocalStorage
- Responsive interface
- Empty-state message when no tasks match the selected filter

## Project Structure

```text
TXON_03/
└── index.html
```

## Run Locally

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the Live Server extension.
4. Keep an internet connection available because Tailwind CSS is loaded from its CDN.

## Data Persistence

The application stores tasks in the browser's LocalStorage under the key `txonTasks`.

- `localStorage.getItem()` retrieves saved tasks.
- `JSON.parse()` converts the stored JSON string into JavaScript data.
- `JSON.stringify()` converts the task array into a string.
- `localStorage.setItem()` saves the updated task list.

Tasks are stored in the current browser and origin. They are not automatically synchronized between different browsers or devices. Clearing the browser's site data may remove them.

## CRUD Operations

| Operation | Implementation |
|---|---|
| Create | Add a new task through the input form |
| Read | Render tasks from the JavaScript array |
| Update | Edit task text or toggle completion status |
| Delete | Remove a task or clear completed tasks |

## Key JavaScript Concepts

- Arrays and objects
- `map()`, `filter()`, and `find()`
- DOM manipulation
- Event listeners
- LocalStorage
- JSON parsing and stringification

## Learning Outcomes

- Implementing CRUD functionality in the browser
- Saving and retrieving data with LocalStorage
- Filtering and updating arrays of objects
- Providing clear visual feedback for task status

## Internship

**Program:** TXON Internship Program  
**Task:** 03 - Dynamic To-Do List Application (CRUD)  
**Developer:** Bikash Gosain
