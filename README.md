# Scientific Calculator

A simple, functional scientific calculator built with React.

## Features

*   **Basic Design:** A clean, no-nonsense interface that focuses on functionality.
*   **Standard Operations:** Add, subtract, multiply, and divide.
*   **Scientific Functions:** Sine, cosine, tangent, square root, power, and logs.
*   **History:** Keeps track of your recent calculations.
*   **Keyboard Support:** Type numbers and operators directly.

## Tech Stack

*   React
*   Tailwind CSS
*   Vite

## Setup

1.  **Clone:**
    ```bash
    git clone <repository-url>
    cd scientific_calculator
    ```

2.  **Install:**
    ```bash
    npm install
    ```

3.  **Run:**
    ```bash
    npm run dev
    ```

4.  **Open:**
    Go to `http://localhost:5173` in your browser.

## Usage

*   Click buttons or use your keyboard.
*   Press `AC` to clear.
*   Click the clock icon to see history.





cd scientific-calculator
git add Dockerfile .dockerignore README.md
git commit -m "Add Docker support and update README with containerization instructions"
git push origin main




docker build -t scientific-calculator .


docker run -p 3000:3000 scientific-calculator

