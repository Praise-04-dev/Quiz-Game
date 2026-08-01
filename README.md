# Quiz Game! 🧠

A simple, responsive multiple-choice quiz game built with vanilla HTML, CSS, and JavaScript. Answer a set of general knowledge questions, track your score in real time, and get a fun result message based on how you did.

## Features

- **Three-screen flow** — start screen, quiz screen, and results screen
- **Live scoring** — score updates instantly after each answer
- **Answer feedback** — correct answer highlighted in green, your incorrect pick highlighted in red
- **Progress bar** — visually tracks how far through the quiz you are
- **Dynamic result message** — different messages depending on your final percentage
- **Restart option** — replay the quiz without reloading the page
- **Responsive design** — adapts to smaller screens (≤500px)

## Demo

Open `index.html` in your browser to play.

## Project Structure

```
├── index.html    # Markup for the three screens (start, quiz, result)
├── style.css     # Styling, layout, and responsive breakpoints
└── script.js     # Quiz logic, state management, and DOM updates
```

## How It Works

1. **Start Screen** — Click "Start Quiz" to begin.
2. **Quiz Screen** — Each question displays four answer options. Selecting an answer:
   - Locks further input until the next question loads
   - Highlights the correct answer in green
   - Highlights your choice in red if incorrect
   - Advances automatically after a short delay
3. **Result Screen** — Shows your final score out of the total questions, along with a message:
   - 100% → "Perfect! You're a genius!"
   - 80%+ → "Great job! You know your stuff!"
   - 60%+ → "Good effort! Keep learning!"
   - 40%+ → "Not bad! try again to improve!"
   - Below 40% → "Keep Studing! You'll get better!"
4. Click "Restart Quiz" to reset your score and play again.

## Customizing Questions

Questions live in the `quizQuestions` array in `script.js`. Each entry follows this shape:

```js
{
  question: "Your question here?",
  answers: [
    { text: "Option A", correct: false },
    { text: "Option B", correct: true },
    { text: "Option C", correct: false },
    { text: "Option D", correct: false },
  ],
}
```

Add, remove, or edit entries in the array to change the quiz content — the question counter, progress bar, and max score all update automatically based on the array length.

## Tech Stack

- HTML5
- CSS3 (Flexbox, media queries)
- Vanilla JavaScript (DOM manipulation, event listeners)

No frameworks, build tools, or dependencies required.

## Getting Started

1. Clone or download this repository
2. Open `index.html` in any modern web browser
3. Start quizzing!

## Author

Praise Oluleye — [GitHub](https://github.com/Praise-04-dev)

## License

This project is open source and available for personal or educational use.