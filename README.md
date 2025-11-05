Sum Calculator App (React)
Objective

A simple React application that allows users to input two numbers and dynamically display their sum.
This project demonstrates:

Managing state with React Hooks (useState)

Controlled form components

Event handling (onChange, onClick)

Rendering dynamic UI

Project Structure
sum-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   └── SumCalculator.jsx
│   ├── App.jsx
│   ├── index.js
│   └── App.css
├── package.json
└── README.md

Installation and Run

Clone the project

git clone https://github.com/tinphan247/Sum-App-React.git
cd Sum-App-React


Install dependencies

npm install


Run the application

npm start


Then open the browser at http://localhost:3000.

Features

Two input fields for entering numbers

"Calculate Sum" button

Displays result dynamically

Validates empty or invalid input

Clean and simple UI

Technologies Used

React (Functional Components)

useState Hook

CSS for styling

Deployment (GitHub Pages)

Install GitHub Pages

npm install gh-pages --save-dev


In package.json, add:

"homepage": "https://tinphan247.github.io/Sum-App-React",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}


Deploy the project

npm run deploy


The app will be available at:
https://tinphan247.github.io/Sum-App-React