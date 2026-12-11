# TensorFlow.js Image Classification

A browser-based image classification demo using TensorFlow.js and MobileNet. The page loads a sample image and displays the three top predicted image classes.

## Features

- Loads the MobileNet model in the browser
- Classifies an HTML image element
- Displays the top three prediction labels
- Uses TensorFlow.js CPU/WebGL backends when available

## Technology

- HTML and JavaScript
- TensorFlow.js
- TensorFlow.js MobileNet model
- jsDelivr CDN

## Run locally

1. Install Node.js if you want to use a simple local server.
2. From the repository directory, start a static server:

   ```bash
   npx http-server .
   ```

   Alternatively, serve the directory with any static web server.

3. Open the local URL printed by the server in a browser.
4. Wait for the MobileNet model to load, then review the three predictions shown below the image.

The browser loads TensorFlow.js and the model at runtime from a CDN.

## Customize the demo

- Replace the `src` attribute of `#img` in `index.html` to classify another image.
- Update `index.js` to inspect or display additional prediction scores.
- Use an image URL that permits browser cross-origin access. For local image files, serve the file from the same web origin or configure cross-origin permissions appropriately.
- The current demo demonstrates image classification, not object detection with bounding boxes.

## Privacy

- Do not use images containing personal, confidential, or sensitive subjects unless authorized.
- When serving a custom image, consider whether the image host can receive, log, or retain requests.
- TensorFlow.js processes an image according to the page's implementation and model-provider configuration; inform users before processing sensitive camera or uploaded imagery.
- Keep API keys, internal URLs, and deployment credentials out of source files and public configuration.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html` | Page markup and TensorFlow.js/MobileNet script loading |
| `index.js` | MobileNet loading, image classification, and result rendering |
| `package-lock.json` | Locked npm dependency metadata |
