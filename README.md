# Calculator

A browser-based calculator built with vanilla `HTML`, `CSS`, and `JavaScript`, **inspired by the design of the iOS calculator** ([Apple Support](https://support.apple.com/en-us/105121)).

## Overview
This project implements a functional four-operation calculator that supports basic arithmetic, input editing, and stateful calculations. It focuses on clear UI behavior, predictable state management, and direct DOM interaction without using any external libraries or frameworks.

## Features
- Basic arithmetic operations (`+`, `-`, `*`, `/`)
- Decimal number support
- Clear all (`AC`) and single-character delete (`C`) functionality
- Percentage input (converts the current number to a decimal, e.g., `50` → `0.5`)
- Responsive button layout using CSS Grid
- iOS-inspired visual design

## Example Usage
1. Enter `2`, press `+`, then `3`, and press `=` → Display shows `5`
2. Enter `50`, press `%` → Display shows `0.5`
3. Press `C` to delete the last digit or `AC` to reset the calculator

## Technical Details
- Application state managed using separate variables for operands and the operator
- Button interactions handled through event-driven JavaScript functions
- Calculator display updated dynamically via DOM manipulation
- Input validation included for division by zero

## Getting Started
1. Clone or download the repository  
2. Open the `index.html` file in a modern web browser  
3. Use the on-screen buttons to perform calculations

## Technologies
- `HTML`
- `CSS`
- `JavaScript` (Vanilla)

## Learning Objectives
- Practice managing application state in JavaScript
- Implement conditional logic and control flow
- Handle user input and UI updates through DOM manipulation
- Build a clean, responsive layout using CSS Grid

## Future Improvements
- Add keyboard input support
- Improve percentage calculation behavior
- Refactor logic into reusable functions or modules
- Enhance accessibility and ARIA support
- Include screenshots or GIF demo of the calculator in action
