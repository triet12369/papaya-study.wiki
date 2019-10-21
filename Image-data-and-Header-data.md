# ImageData

Access image data at: `papayaContainers[0].viewer.screenVolumes[0].volume.imageData`

`imageData` child components:
   
    - `data`: contains image pixel data, 

`size = (volume.header.imageDimensions.slices.xDim * volume.header.imageDimensions.slices.yDim) * volume.header.imageDimensions.slices`)

    - `pad`: boolean

# Header

Access header at: `papayaContainers[0].viewer.screenVolumes[0].volume.header`

`header` child components:

    -`error`: boolean

    -`fileFormat`

    -`imageDescription`

    -`imageDimensions`

    -`imageRange`

    -`imageType`

    -`orientation`

    -`orientationCertainty`

    -`origin`

    -`voxelDimensions`

