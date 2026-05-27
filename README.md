A responsive React application that dynamically renders cards showcasing various 4.0 Technologies (Data Scientist, IoT Developer, VR Developer, and ML Engineer). The project demonstrates component reusability, prop drilling, and dynamic list rendering in React.

🚀 Technologies Used
React.js – A JavaScript library for building component-based user interfaces.

JavaScript (ES6+) – Used for array manipulation (.map()), object destructuring, and dynamic component rendering.

CSS3 – Used for custom layouts, dynamic border colors via template literals, and responsive design grid structures.

HTML5 – Used to structure semantic elements like lists (<ul>, <li>) and imagery.

✨ Features
Reusable Components: Implements a generic <CardItem /> component that accepts unique details via props.

Dynamic List Rendering: Renders a list of cards dynamically from an array of objects using JavaScript's .map() method.

Responsive Layout: Features a grid layout that seamlessly scales from mobile screens (single-column) to larger desktop viewports (two-column grid).

Dynamic Design Classes: Injects border styles dynamically onto individual cards using template literals (${className}).

🛠️ Project Structure
Plaintext
src/
├── components/
│   └── CardItem/
│       ├── index.js      # CardItem Component (Receives props & structures HTML)
│       └── index.css     # Styles specific to CardItem (Border highlights)
├── App.js                # Core App Component (Holds data array & passes props)
├── App.css               # Global application styles & layout grids
└── index.js              # Application entry point
💻 Getting Started
Follow these instructions to get the project up and running on your local machine:

1. Prerequisites
Make sure you have Node.js installed on your machine.

2. Installation
Clone the repository and install the project dependencies by running:

Bash
npm install
3. Run the Application
Start the local development server:

Bash
npm start
The app will open automatically in your browser at http://localhost:3000.

📝 Important Requirements Satisfied
Unique Keys: Every item rendered via the map loop uses the dataset's unique id as its key prop.

Accessibility (Alt Tags): Every card image dynamically assigns the title text to its alt attribute to ensure proper accessibility and test pass compliance.
