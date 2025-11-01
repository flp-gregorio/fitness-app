# Smol to Swole

A simple, single-page fitness app designed to guide you through a 30-session workout program and track your progress. Built with Vue 3, Vite, and TypeScript.

## Features

  * **Predefined Workout Plan**: Follows a 30-session **Push / Pull / Legs** split (a "Bro Split") with predefined warmups and exercises for each day.
  * **Progress Tracking**: Log the weights you use for each exercise. Your progress is automatically saved to your browser's local storage.
  * **Sequential Unlocking**: Workouts are completed in order. You must finish a workout before moving on to the next, helping you stay consistent.
  * **Exercise Descriptions**: Not sure how to perform an exercise? Click the info icon next to any exercise to see a detailed description in a modal.
  * **Daily Tips**: The dashboard greets you with a random health and fitness fact to keep you motivated and informed.
  * **Dark Mode**: Includes a toggle for light and dark themes, powered by `@vueuse/core`.

## Tech Stack

  * **Framework**: [Vue 3](https://vuejs.org/) (using Composition API)
  * **Build Tool**: [Vite](https://vitejs.dev/)
  * **Language**: [TypeScript](https://www.typescriptlang.org/)
  * **Styling**: `fanta.css` (a custom, lightweight CSS file included in the project)
  * **Utilities**: [@vueuse/core](https://vueuse.org/) (for dark mode toggle)

-----
