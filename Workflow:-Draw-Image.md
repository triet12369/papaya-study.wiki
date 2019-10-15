# Draw Images

Using HTML5 Canvas element.

**Input: `screenVolumes[stackIndex].imageData`**

1. Convert to `ImageData` object of Canvas: https://developer.mozilla.org/en-US/docs/Web/API/ImageData
    - In Papaya, this object is handled at `/viewer/screenslice.js`, `imageDataDraw`
    - `imageDataDraw.data` is an 1D array with `size = xDim*yDim*4 (RGB and Alpha)`
2. Call `contextMain.putImageData(imageDataDraw, 0, 0);` to draw image

