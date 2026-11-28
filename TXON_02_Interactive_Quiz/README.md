# TXON Internship - Task 02: Interactive Quiz Application

A responsive multiple-choice quiz application created as **Task 02** of the TXON Internship Program.

## Built With

- HTML5
- Tailwind CSS (loaded through the Tailwind CDN)
- JavaScript (DOM manipulation)

## Features

- Start screen to begin the quiz
- Ten multiple-choice questions stored in a JavaScript array of objects
- Questions displayed sequentially
- Four selectable options for each question
- Immediate feedback after an answer is selected
- Correct answers highlighted in green
- Incorrect selections highlighted in red
- Progress bar and question counter
- Automatic score calculation
- Personalized feedback based on the final percentage
- Restart functionality without refreshing the page
- Responsive layout

## Project Structure

```text
TXON_02/
└── index.html
```

## Run Locally

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the Live Server extension.
4. Keep an internet connection available because Tailwind CSS is loaded from its CDN.

## How It Works

1. Quiz questions, options, and correct answer indexes are stored in the `questions` array.
2. JavaScript displays the current question and creates the option buttons dynamically.
3. When an option is selected, the application checks the answer and displays feedback.
4. The user moves through the quiz using the Next Question button.
5. At the end, the application calculates and displays the score and personalized feedback.
6. Restart Quiz resets the quiz state without reloading the page.

## Key JavaScript Concepts

- Arrays and objects
- Functions and conditional statements
- `addEventListener()`
- `getElementById()`
- `createElement()`
- `textContent` and `innerHTML`
- `classList`
- DOM manipulation

## Learning Outcomes

- Managing structured data in JavaScript
- Creating and updating HTML elements dynamically
- Handling user interactions
- Tracking quiz progress and calculating scores

## Internship

**Program:** TXON Internship Program  
**Task:** 02 - Interactive Quiz Application  
**Developer:** Bikash Gosain
