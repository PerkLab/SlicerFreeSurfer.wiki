The FreeSurfer Importer module can be used to automatically import multiple files from a single directory.

![FreeSurfer Importer Tutorial](./Images/FreeSurferImporterTutorial.png "FreeSurfer Importer Tutorial")

1. Select the FreeSurfer directory containing the files
2. Select the image volumes to be imported
3. Select the segmentations to be imported
4. Select the models to be imported
    - Models will be imported using the coordinate system of the orig.mgz file as a reference
5. Select the scalar overlays to be imported
    - Scalar overlays will be applied to models of the matching hemisphere (lh/rh) that are also being imported
6. Click "Load"