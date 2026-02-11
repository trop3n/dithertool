# Dither Tool

A web-based image dithering tool built with [p5.js](https://p5js.org/) and Vite.

## Features
- **Upload Image:** Support for standard image formats.
- **Dither Algorithms:**
  - Threshold
  - Random
  - Bayer 4x4 (Ordered)
  - Atkinson (Error Diffusion)
  - Floyd-Steinberg (Error Diffusion)
- **Pixelation:** Adjustable pixel size control.
- **Download:** Save the processed image.

## Setup & Run

1.  **Install Dependencies:**
    ```bash
    npm install
    ```

2.  **Start Development Server:**
    ```bash
    npx vite
    ```
    Open the URL shown in the terminal (usually `http://localhost:5173`) to use the tool.

3.  **Build for Production:**
    ```bash
    npm run build
    ```
    The output will be in the `dist` folder.

## Usage
- Click **Upload Image** to select an image from your computer.
- Select a **Dither Type** from the dropdown.
- Adjust **Pixel Size** slider to change the "retro" look resolution.
- Click **Download** to save the result.
