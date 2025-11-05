Sum Calculator App (React)
Objective

A simple React application that allows users to input two numbers and dynamically display their sum.
This project demonstrates:

Handling state with React Hooks (useState)

Controlled components (form inputs)

Event handling (onChange, onClick)

Dynamic rendering in React

Project Structure
sum-app/
├── src/
│   ├── components/
│   │   └── SumCalculator.jsx
│   ├── App.jsx
│   ├── index.js
│   └── App.css
├── package.json
└── README.md

Installation & Run

Clone or create the React project

npx create-react-app sum-app
cd sum-app


Replace the contents of the src folder with the files from this project.

Install dependencies

npm install


Start the app

npm start


Then open your browser at http://localhost:3000

Features

Two input fields for number entry

“Calculate Sum” button

Displays the calculated result instantly

Validation for empty or non-numeric inputs

Simple, clean UI with responsive layout

Technologies Used

React (Functional Components)

useState Hook

CSS for styling

Example UI
----------------------------
 Sum Calculator
----------------------------
 Number 1: [   10   ]
 Number 2: [   20   ]
 [ Calculate Sum ]
----------------------------
 Result: 30
----------------------------

Deployment

You can deploy this project using:

GitHub Pages

Vercel

Netlify

Example for GitHub Pages:

npm install gh-pages --save-dev
npm run build
npm run deploy
