# Load images

1. Input: Image URLs, Base64, Binary
2. Input type: Array, Example: 
    - Single image: `["data/myBaseImage.nii.gz"]`
    - Image with overlay: `["data/myBaseImage.nii.gz", "data/myOverlay.nii.gz"]`
    - Series: `[["data/series1image1", "data/series1image2"]];`
3. Call `papaya.viewer.Viewer.prototype.loadImage(refs, forceUrl, forceEncode, forceBinary)` where: `refs` is the input array, `forceUrl, forceEncode, forceBinary` are optional flags to force load an image type.
4. If there is at least one image loaded prior, call `papaya.viewer.Viewer.prototype.loadOverlay(refs, forceUrl, forceEncode, forceBinary)`,
else call `papaya.viewer.Viewer.prototype.loadBaseImage(refs, forceUrl, forceEncode, forceBinary)`
5. Call functions to read data from input array:

    - `papaya.volume.Volume.prototype.readBinaryData`
    - `papaya.volume.Volume.prototype.readEncodedData`
    - `papaya.volume.Volume.prototype.readURLs`
    - `papaya.volume.Volume.prototype.readFiles`
    input Array is split into 4 attributes: `files = input Array`, `fileName = inputArray[0].name`, `compressed`, `fileLength`
 
    set callback onFinishedRead

6. Call `readNext` functions for each type of data:

    - `papaya.volume.Volume.prototype.readNextBinaryData`
    - `papaya.volume.Volume.prototype.readNextEncodedData`
    - readURLs doesnt have `readNext` method
    - `papaya.volume.Volume.prototype.readNextFile`

    Generate a `blob` object using `papaya.utilities.PlatformUtils.makeSlice(inputArray[seriesIndex], start, end);`

    Using `FileReader`, call `reader.readAsArrayBuffer(blob)`.

    Image data is stored in `papaya.volume.Volume.rawData`.

    If images are in an archive (.gz), decompress with `papaya.volume.Volume.prototype.decompress`, call papaya.volume.Volume.prototype.finishedDecompress` after finish decompressing.

    Read header data with `Volume.header.readHeaderData`, inputs: `fileName`, `rawData`, `progressMeter`, `dialogHandler`.

    Read image data with `papaya.volume.ImageData.readFileData`, inputs: `header`, `imageData` object.

    **Image data is now stored at `papayaContainer[index].viewer.screenVolumes[index].volume.imageData`.**

7. Possible data types for `imageData` :
    - `Int8Array`
    - `Uint8Array`
    - `Int16Array`
    - `Uint16Array`
    - `Int32Array`
    - `Uint32Array`
    - `Float32Array`
    - `Float64Array`

    