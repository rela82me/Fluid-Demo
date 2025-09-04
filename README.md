# WebGL Fluid Simulation

A real-time, interactive 2D fluid simulation running in your browser, powered by WebGL.

This project is a self-contained HTML file that demonstrates a GPU-based fluid dynamics simulation using the Navier-Stokes equations. Interact with the simulation by clicking and dragging your mouse or using touch on mobile devices.

_(Image from the original project by Pavel Dobryakov)_

## Features

- **Real-time Interaction**: Stir the fluid with your mouse or touch.
- **High-Resolution Graphics**: Utilizes GPU power for high-resolution dye and velocity fields.
- **Advanced Visual Effects**:
  - Bloom
  - Sunrays
  - Volumetric-like shading
- **Customizable**: Tweak simulation parameters directly in the code.
- **Responsive**: Adapts to any screen size and aspect ratio.
- **Cross-compatible**: Works on WebGL2 and WebGL1-enabled browsers, with graceful degradation for older hardware.
- **Mobile-friendly**: Supports touch controls and adjusts resolution for performance on mobile devices.

## Controls

- **Mouse Click/Drag**: Add color and force to the fluid.
- **Spacebar**: Add a burst of random splats.
- **'P' key**: Pause or resume the simulation.
- **'C' key**: Toggle the automatic color-changing "colorful" mode.

## How to Run Locally

Since this is a single HTML file with no external dependencies, running it is straightforward. However, for best results and to avoid potential browser security restrictions, it's recommended to serve the file using a local web server.

### Option 1: Using VS Code Live Server

1.  Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in Visual Studio Code.
2.  Open the project folder in VS Code.
3.  Right-click on `fluiddemo.html` and select "Open with Live Server".

### Option 2: Using Python

1.  Make sure you have Python installed.
2.  Open a terminal or command prompt in the project directory.
3.  Run one of the following commands:
    - **Python 3**: `python -m http.server`
    - **Python 2**: `python -m SimpleHTTPServer`
4.  Open your web browser and navigate to `http://localhost:8000/fluiddemo.html`.

### Option 3: Simple File Open

You can also try opening the `fluiddemo.html` file directly in your web browser. This may work in most modern browsers.

## Configuration

You can easily customize the simulation's appearance and behavior by modifying the `config` object at the top of the `<script>` tag in `fluiddemo.html`.

```javascript
let config = {
  SIM_RESOLUTION: 128,
  DYE_RESOLUTION: 1024,
  DENSITY_DISSIPATION: 1,
  VELOCITY_DISSIPATION: 0.2,
  PRESSURE: 0.8,
  CURL: 30,
  SPLAT_RADIUS: 0.25,
  SHADING: true,
  COLORFUL: true,
  BLOOM: true,
  SUNRAYS: true,
  // ... and more
};
```

A few key parameters:

- `SIM_RESOLUTION`: The resolution of the velocity simulation grid. Higher values are more accurate but more computationally expensive.
- `DYE_RESOLUTION`: The resolution of the color (dye) grid. Higher values produce sharper visuals.
- `DENSITY_DISSIPATION`: How quickly the dye fades away.
- `VELOCITY_DISSIPATION`: The friction of the fluid. Lower values mean the fluid flows for longer.
- `PRESSURE`: The pressure value used in the pressure solver. Affects how the fluid spreads.
- `CURL`: The amount of vorticity (small-scale rotational details) to add to the simulation.
- `SPLAT_RADIUS`: The size of the interactive splats.
- `BLOOM`, `SUNRAYS`, `SHADING`: Toggles for post-processing effects.

## Credits

This project is based on the brilliant work of Pavel Dobryakov's WebGL-Fluid-Simulation. The code in this repository is a slightly modified version of his original implementation, packaged into a single file for simplicity.
