# FastAPI Docker VScode

This is a simple FastAPI application set up to run in a Docker container with debugging support for Visual Studio Code.

## Prerequisites

*   Docker
*   Visual Studio Code
*   VSCode Extension: [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

## How to Run

1.  **Build the Docker image:**

    ```bash
    docker build -t fastapi-app .
    ```

2.  **Run the Docker container:**

    ```bash
    docker run -p 8000:8000 fastapi-app
    ```

    The application will be available at `http://localhost:8000`.

## How to Run with Docker Compose

1.  **Build and run the container:**

    ```bash
    docker-compose up --build
    ```

    The application will be available at `http://localhost:8000`.

## How to Debug

1.  **Build the Docker image** (if you haven't already):

    ```bash
    docker build -t fastapi-app .
    ```

2.  **Run the Docker container with the debug port exposed:**

    ```bash
    docker run -p 8000:8000 -p 5678:5678 fastapi-app
    ```

3.  **Start the debugger in VSCode:**
    *   Open the project folder in VSCode.
    *   Go to the "Run and Debug" view (Ctrl+Shift+D).
    *   Select the "Python: Attach to Docker" configuration from the dropdown menu.
    *   Click the green play button to start debugging.

    The debugger will attach to the application running inside the Docker container. You can now set breakpoints in your code and inspect variables.
