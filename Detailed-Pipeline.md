The processing steps and their order are described below. Some steps are always performed. Optional steps are marked in **bold**.

1. Set-up steps
   1. Create output directory.
   1. Copy images (to avoid overwriting originals).
   1. If images are compressed (`.nii.gz`) then uncompress them.
   1. **Collapse labels**
      * Combine labels as specified in `opt.labels.part`, described [here](Options-Structure#set-up-options).
      * Can be used to select a subset of labels (e.g. if the input label image has voxels 1 = umbra and 2 = penumbra, you may wish to use only label 1 for cost function masking in the segmentation step).
      * Can be used to group combinations of labels.
1. **Erode**
   * Remove a few of the outer voxels.
1. **Reset origin**
   * Important for CT.
   * Also resize voxels if `opt.do.vx` is set.
1. **Realign to MNI space**
1. **Reorient**
   * Reslice so that image data is in world space.
1. **Crop**
   * Crop the images to remove unneccesary data.
1. **Coregister**
   * Set one of the images as reference and coregister the others to it.
1. **Denoise**
   * Denoise the images.
   * Only done if not using super-resolution.
   * Always followed by another coregistration step.
1. The below steps are for creating images of equal size, either by MTV super-resolution<sup>[2](home#ref2)</sup>, or by just simply reslicing.
   1. EITHER **super-resolve images**
      * Always followed by another coregistration step.
   1. OR **reslice**
      * Make images the same dimensions by reslicing, using a selected image as reference.
      * Also resize voxels if `opt.do.vx` is set.
   1. OR **resize voxels**
      * If neither resetting origin nor applying bounding box
   1. OR do nothing.
1. **SPM BB**
   * Crop to SPM12 bounding box.
   * Use custom dimensions if specified.
   * Also resize voxels if `opt.do.vx` is set.
1. If `paths` specifies label images, reslice these.
1. **Segment**
   * Run SPM12 unified segmentation.
   * Combines multi-channel data. All images must be in the same space.
   * Can output deformation fields for precise non-linear warp to MNI space.
   * Can use cost function masking, e.g. to exclude tumour voxels from the estimation of the warp to MNI space.
1. **BF corr**
   * Apply bias field correction (requires segmentation).
1. **Skull strip**
   * Strip the skull (requires segmentation).
1. **Register to template**
   * If a template is specified, reslice and affinely register images to the template.
1. **Write normalised**
   1. Non-linearly warp images and labels to MNI space (requires segmentation).
1. **Intensity normalisation**
   * Normalise image intensities using the range in `opt.int_norm.rng`.
1. **Write 2D version**
1. Output steps
   1. Assign created filenames to output variable.
   1. **Save images in native space**
   1. If original images were compressed (`.nii.gz`) then compress the output.
   1. **Write MAT**
      * Save the orientation matrix as a MATLAB .mat file.
