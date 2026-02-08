🚦 Interactive Traffic Scenario Builder

A lightweight, web-based 3D traffic simulation tool built with Three.js. Design complex intersection scenarios, visualize traffic flow, and share your simulations instantly.

✨ Features

3D Intersection Environment:

Realistic road markings, crosswalks, and lanes.

Orthographic camera view for clear, diagrammatic visualization.

Multi-Type Traffic Actors:

🚗 Cars: Available in multiple colors (Blue, Red, White, Black, Green, Orange).

🚲 Cyclists: Distinct behavior and speed profiles.

🚶 Pedestrians: Logic for crossing interactions.

Precise Path & Logic:

Start/End Points: Support for North, South, East, and West directions.

Realistic Turning: Vehicles follow smooth curves; left turns adhere to proper 90-degree intersection logic.

Configurable Parameters: Customize initial speed (km/h) and start delay (seconds) for every actor.

Playback Controls:

Play/Pause: Toggle simulation state.

Reset: Instantly return all actors to starting positions.

Loop Mode (∞): Automatically restart the scenario upon completion for continuous display.

Save & Share:

Local Save: Persist your scenarios in the browser's Local Storage.

Shareable URLs: Generate unique links containing the entire scenario data to share with colleagues or embed in docs.

🚀 Getting Started

Online Demo

Click here to view the Live Demo (Note: After deploying to GitHub Pages, replace the # above with your actual URL)

Running Locally

You don't need a backend server to run this project. It is a static web application.

Clone the repository

git clone [https://github.com/your-username/traffic-simulator.git](https://github.com/your-username/traffic-simulator.git)


Open the application
Simply open index.html in any modern web browser (Chrome, Firefox, Safari, Edge).

🛠️ Usage Guide

Configure Actors:

Use the right sidebar to select vehicle type, color, route (Start → End), speed, and delay.

Click "+ Add" to place them in the scene.

Control Timeline:

The top-left floating control bar allows you to Play, Reset, or toggle Loop mode.

The list in the sidebar shows all active actors with their specific delay and speed settings.

Save/Load:

Use the "Save Scene" button to save your current setup as a preset.

Use the dropdown menu to load "Empty", "Left Turn Yield", or your custom saved scenarios.

🏗️ Technology Stack

HTML5 / CSS3: UI layout and styling.

JavaScript (ES6+): Core simulation logic.

Three.js: 3D rendering engine for the environment and actors.

📄 License

This project is open source and available under the MIT License.

Created for traffic visualization and educational purposes.