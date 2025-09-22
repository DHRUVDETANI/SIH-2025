# SIH 2025
                                        Mann Mitra | Your Student Wellness Companion


This document provides a detailed explanation of the Mann Mitra website's frontend codebase. Mann Mitra is a single-page application designed as a student wellness companion, offering proactive mental health support through engaging, safe, and culturally resonant tools.

✨ Features
Role-Based Authentication: Separate login/signup flows and dashboards for Students, Counselors, and Administrators.

Dynamic UI: Navigation and UI elements adapt based on the logged-in user's role.

Theme Toggling: Users can switch between light and dark themes, with the preference saved locally.

Language Localization: Supports English and Hindi translations for all UI text.

Student Dashboard: Visualizes academic performance, stress levels, and wellness engagement using interactive charts.

Progress Analyzer: Provides AI-generated insights based on academic and wellness data.

Interactive Tools: Includes a Stress Reliever Breathing Game, an AI Bestfriend Chatbot, and an AI Stress Assessment.

Resource Hub: A filterable collection of videos, audio guides, and books.

Counselor & Admin Tools: Dedicated dashboards for counselors to manage cases and for admins to view platform analytics and manage users.

Community Forum: An anonymous space for students to share thoughts, like posts, and comment.

Responsive Design: A mobile-first design that ensures a seamless experience across all devices.

💻 Technology Stack
The website is built entirely with standard frontend technologies, making it lightweight and easy to run.

HTML5: For structuring the content and various application pages.

CSS3: For styling, including:

CSS Variables: For easy theme management (light/dark modes).

Flexbox & Grid: For modern, responsive layouts.

Animations & Transitions: For a smooth user experience.

JavaScript (ES6+): For all client-side logic, including:

DOM manipulation and event handling.

Single-Page Application (SPA) routing logic.

State management (using localStorage and sessionStorage).

Chart.js: A JavaScript charting library used for rendering data visualizations on the dashboards.

Font Awesome: For icons used throughout the website.

📂 File Structure
The entire application is self-contained within a single index.html file.

mann-mitra/
└── index.html
<style> block: Contains all the CSS rules.

<body> block: Contains the initial HTML structure.

<script> block: Contains all the JavaScript logic, which dynamically injects the full application HTML into the body on page load.

Note: For a larger, production-grade application, this structure would be split into separate .html, .css, and .js files for better organization and maintainability.

🔧 Codebase Breakdown
The JavaScript code is the core of this application, managing everything from authentication to dynamic page rendering.

HTML Structure (Dynamically Injected)
The JavaScript injectHTML() function populates the <body> with the application's full structure, which includes:

#preloader: A loading animation shown on startup.

#login-page & #signup-page: Authentication screens with role selection.

#app-wrapper: The main container for the application, visible after login. It holds the header, main content, and footer.

Pages: Each feature or section is a <div> with the .page class (e.g., #home, #resources, #student-dashboard). Only one page is active at a time.

Modals: Hidden <div> overlays for creating new posts or adding sessions.

CSS Styling
The CSS uses a modern, variable-based approach.

--root variables: Define the color palette, fonts, and layout values.

body.dark-mode: A dedicated class that overrides the root variables to apply the dark theme.

Responsive Design: Media queries (@media) adjust layouts for tablet and mobile screens, hiding desktop navigation in favor of a slide-out hamburger menu.

JavaScript Logic
The script runs within a DOMContentLoaded event listener and follows a modular, function-based structure.

Initialization ((() => { ... })()):

The script starts with a self-invoking function.

It calls injectHTML() to load the UI structure.

It checks sessionStorage to see if a user is already logged in. If so, it calls setupMainApp(); otherwise, it calls setupAuth().

It applies the theme and language from localStorage.

Authentication (setupAuth()):

Manages the logic for the login and signup forms.

Handles role selection, which is required before the forms are displayed.

User credentials and roles are saved in localStorage for simulation purposes (no backend).

On successful login, sessionStorage is updated, and setupMainApp() is called.

Main Application (setupMainApp()):

This function runs after a user is authenticated.

Role-based Navigation: It reads the user's role from sessionStorage and dynamically builds the navigation menu with appropriate links.

Event Listeners: Sets up all global event listeners for navigation clicks, dropdowns, theme/language toggles, and logout.

Page Routing (showPage()): A core function that hides all .page elements and shows only the one with the requested ID, creating the SPA experience.

Feature Initialization (setupFeatureListeners()):

A pageChanged custom event is dispatched every time showPage() is called.

This event triggers a switch statement that calls the specific setup function for the newly active page (e.g., setupStudentDashboard(), setupBreathingGame()).

This ensures that charts and other complex elements are only initialized when they are visible, saving resources.

destroyAllCharts() is called before initializing new ones to prevent memory leaks.

Component Functions:

setup...Dashboard(): These functions use the createChart() utility to render charts with predefined data using Chart.js.

setup...Chatbot(): Implement the logic for the interactive chatbots, managing conversation flow and user input.

setupCommunityFeed(): Simulates a backend by using localStorage to store and retrieve posts, likes, and comments.

setupSessionsPage(): Renders session cards and manages the modal for adding new sessions, also using localStorage.

🚀 How to Run (Local Development)
Since the entire application is a single HTML file, no server is needed.

Clone the repository or download the code.

Save the code: Ensure the file is named index.html.

Open in Browser: Simply double-click the index.html file or drag it into your web browser (e.g., Chrome, Firefox, Edge).

The application will load, and you can create a new user or use an existing one to explore its features.

🔮 Future Enhancements
Backend Integration: Connect the application to a real backend (e.g., Node.js/Express, Django, Flask) and a database (e.g., MongoDB, PostgreSQL) to handle real user data, authentication, and persistence.

Code Splitting: Separate the HTML, CSS, and JavaScript into individual files for better organization and maintainability.

AI Integration: Replace the hardcoded chatbot logic with a real AI service like the Google Gemini API or OpenAI API for more dynamic and intelligent conversations.

Real-time Features: Use WebSockets for live notifications and real-time updates in the community feed.

Testing: Implement unit and integration tests for the JavaScript logic using a framework like Jest or Mocha.