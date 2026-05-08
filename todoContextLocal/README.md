# Todo App with Context API & LocalStorage

## Description

A modern React Todo application built using Context API for global state management and LocalStorage for persistent data storage.
This project focuses on component-based architecture, CRUD operations, and efficient state sharing across the application.

## Features

* Add new todos
* Edit existing todos
* Delete todos
* Mark todos as completed
* Persistent storage using LocalStorage
* Global state management with Context API
* Reusable and modular components
* Responsive UI with Tailwind CSS

## Key Concepts & Learning

### Context API

Implemented global state management to share todo data and actions across components without prop drilling.

### Custom Hook (useTodo)

Created a reusable custom hook for cleaner and simpler context access.

### CRUD Operations

Implemented:

* Create Todo
* Update Todo
* Delete Todo
* Toggle Completion Status

### LocalStorage

Stored todos in browser LocalStorage to persist data after page refresh.

### State Management (useState)

Managed dynamic UI updates and todo state changes.

### Component Architecture

Built reusable components like:

* TodoForm
* TodoItem

## Tech Stack

* React (Vite)
* JavaScript
* Context API
* Tailwind CSS
* LocalStorage API

## Getting Started

npm install
npm run dev

## Application Flow

1. User adds a todo using the form
2. Todo is added to global state through Context API
3. Todos are displayed dynamically in the UI
4. User can:

   * Edit todo
   * Delete todo
   * Mark todo as completed
5. Updated todos are saved to LocalStorage automatically

## Project Purpose

This project is part of my React learning journey, focusing on mastering Context API, component communication, CRUD operations, and persistent state management.

## Author
Bikram Boxi

