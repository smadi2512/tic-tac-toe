# 🎮 Tic Tac Toe Game

![React](https://img.shields.io/badge/React-19.2.0-61DAFB?logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript)
![Vite](https://img.shields.io/badge/Vite-4.5.14-646CFF?logo=vite)



A classic **Tic Tac Toe game** built with React.js.

I developed this project as part of a guided exercise, and enjoyed turning Tic Tac Toe game into real code, while deeply understanding and practicing the basics of React concepts such as **state management, lifting state up, derived state, conditional rendering, and component composition.**

---

## 🚀 Features

- **Two-player mode** – play with a friend.
- **Edit player names** before starting the game.
- **Game log** – displays a history of moves.
- **Active player highlighting**.
- **Game over screen** – shows the winner or a draw message.
- **Reset** the game board and **play again**.

---

## 🛠️ Tech Stack

- **React** (with hooks)
- **CSS3/Styling**
- **JavaScript (ES6+)**
- **Vite** (for development and build)

---

## 📚 Learning Goal

This project demonstrates fundamental React concepts:

- ✅ **State Management**: Using `useState` for game state
- ✅ **Derived State**: Computing values from existing state (deriveWinner, deriveGameBoard, ...)
- ✅ **Lifting State Up**: Sharing state between components via **`props`**
- ✅ **Component Composition**: Building complex UIs from simple pieces
- ✅ **Conditional Rendering**: Dynamic UI based on state
- ✅ **List Rendering**: Rendering arrays of components with keys
- ✅ **Immutability**: Proper state updates in React

---

## 📂 Project Structure

```text
tic-tac-toe/
├── src/
│   ├── components/
│   │   ├── Player.jsx
│   │   ├── GameBoard.jsx
│   │   ├── Log.jsx
│   │   └── GameOver.jsx
│   ├── App.jsx
|   ├── index.css
│   ├── index.jsx
│   └── winning-combinations.js
└── package.json

```

---

## ⚙️ Installation & Usage

Clone the repository, install dependencies, and start the development server:

```bash
git clone git@github.com:smadi2512/tic-tac-toe.git
cd tic-tac-toe
npm install
npm run dev
```

Open your browser at http://localhost:5173 (Vite default).

---

## 📸 Screenshots

<table>
  <tr>
    <td>
      <h4 align="center">Start Screen</h4>
      <img src="./src/assets/screenshots/start-screen.png" alt="Start Screen" width="300" />
    </td>
    <td>
      <h4 align="center">During Game</h4>
      <img src="./src/assets/screenshots/during-game.png" alt="During Game" width="300" />
    </td>
    <td>
      <h4 align="center">Game Over</h4>
      <img src="./src/assets/screenshots/game-over.png" alt="Game Over" width="300" />
    </td>
  </tr>
</table>

---

## 🌟 Future Improvements

- 🎨 Improve styling and animations.
- 📱 Enhance mobile responsiveness.

---

## 👩‍💻 Author

Created by **Walaa Smadi**✨ \
Passionate React developer building modern, maintainable, scalable, performant, and user-friendly web apps.

- Email: [walasmadi93@gmail.com](mailto:walasmadi93@gmail.com)
- GitHub: [@smadi2512](https://github.com/smadi2512)
- LinkedIn: [Walaa Smadi](https://www.linkedin.com/in/walaa-bilal-smadi/)

Feel free to fork, star ⭐, and contribute!