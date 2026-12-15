# Number Guessing Web App

This project is a small Express.js web application where users can sign up, log in, and play a number guessing game.

## What this app does

- Allows a user to create an account on the signup page
- Authenticates the user on the login page
- Protects the game route so only logged-in users can access it
- Generates a random number on the server
- Lets the user guess the number within a limited number of attempts
- Provides hints like "think of a larger number" or "think of a smaller number"
- Displays success or failure messages based on the guess

## Tech Stack

- Node.js
- Express.js
- EJS templates
- Express Session
- Cookie Parser

## Project Structure

- `index.js` – main Express app setup and route definitions
- `server.js` – starts the server on port 3000
- `user.controller.js` – handles login, signup, and game logic
- `user.model.js` – stores user data and login validation logic
- `middleware/auth.js` – checks whether the user is logged in
- `middleware/generateRandomNumber.js` – generates the random number used in the game
- `views/` – EJS files for login, signup, and game pages

## How the app works

1. The user visits `/login`.
2. If they do not have an account, they can visit `/signup`.
3. After successful login, the session stores the user's email.
4. The app redirects the user to `/` where the guessing game is available.
5. The game uses cookies to track attempts and the generated random number.
6. The user must guess a number between 1 and 10.
7. After each guess, the app gives a hint and reduces the remaining attempts.

## Installation

1. Open a terminal in the project folder.
2. Install dependencies:

```bash
npm install
```

## Run the app

Start the server:

```bash
node server.js
```

Then open:

```text
http://localhost:3000/login
```

## Demo user

This project includes a default in-memory user for quick testing:

- Email: `krvivi28@gmail.com`
- Password: `vivek28@`

## Notes

- User data is stored in memory only, not in a database.
- The app is a simple learning/demo project and is not production-ready.
- The game is meant for practice and demonstration of Express session + cookie-based logic.
