# Freight Packer

Javascript API:

- Original 3D bin packing solver
- Visualization in webGL/three.js

![UI Mockup](https://raw.githubusercontent.com/chadiik/freight-packer/master/UIX/CargoScreen1.png)

- [UI mockup / UX design](UIX/UIUX-Mockup.pdf)

Demo video: https://youtu.be/tQPdBg9_k-4

## Getting Started

### Prerequisites

- Node.js installed on your machine.

### Installation

Install the project dependencies:

```bash
npm install
```

### Running the Example in Browser

To see the project in action:

1. **Build the example code**:

   ```bash
   npm run example
   ```

   This compiles the source code into the `build/` directory.

2. **Start a local web server**:
   Because of browser security restrictions with loading local files (CORS), you need to serve the files via a local server.

   **Using Python (pre-installed on most systems):**

   ```bash
   python -m http.server 8080
   ```

   **Or using Node.js:**

   ```bash
   npx http-server .
   ```

3. **View in Browser**:
   Open your web browser and go to:
   [http://localhost:8080/example/](http://localhost:8080/example/)

## Available Scripts

In the project directory, you can run the following commands:

### Build Scripts

- `npm run example`: Builds the example application (development mode).
- `npm run build`: Builds the project for production.
- `npm run lib`: Builds the core library (development mode).
- `npm run editor`: Builds the editor component (development mode).
- `npm run loader`: Builds the loader component.
- `npm run compile`: Runs the default webpack configuration.

### Testing

- `npm run test`: Runs the test suite using Jest.
- `npm run watch`: Runs tests in watch mode for development.
