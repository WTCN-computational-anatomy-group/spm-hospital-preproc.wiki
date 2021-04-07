The processing steps and their order are described below. Some steps are always performed. Optional steps are specified in the [options structure](OptionsStructure), and are denoted here by their field name.

1. Create output directory.
1. Copy image (so to not overwrite originals).
1. Collapse labels.
1. `opt.do.erode`
   1. Remove a few of the outer voxels.
1. `opt.do.res_orig`
   1. Reset origin (important for CT).
1. `opt.do.real_mni`
   1. Realign to MNI space.
1. `opt.do.nm_reorient`
   1. Reslice so that image data is in world space.
1. `opt.do.crop`
   1. Crop the images to remove unneccesary data.
1. `opt.do.coreg`
   1. Set one of the images as reference and coregister the others to it.
1. `opt.do.denoise`
   1. Denoise the images.
   1. Only done if not using super-resolution.
   1. Always followed by another coregistration step.
1. The below steps are for creating images of equal size, either by MTV super-resolution, or by just simply reslicing.
   1. EITHER `opt.do.superres`
      1. Super-resolve images.
      1. Always followed by another coregistration step.
   1. OR `opt.do.reslice`
      1. Make images the same dimensions by reslicing, using a selected image as reference.
      1. If a specific voxel size is set (`opt.vx.size`), resize the images to this.
1. `opt.do.bb_spm`
   1. Crop to SPM12 bounding box.
   1. Use specified voxel size if `opt.vx.size` is set.
1. Reslice labels if the image set includes them.
1. `opt.do.segment`
   1. Run SPM12 unified segmentation.
1. `opt.do.bfcorr`
   1. Apply bias field correction (requires segmentation).
1. `opt.do.skullstrip`
   1. Strip the skull (requires segmentation).
1. `opt.pth_template`
   1. If a template is specified, reslice and affinely register images to the template.
1. `opt.do.normalise`
   1. Non-linearly warp images and labels to MNI space (requires segmentation).
1. `opt.do.int_norm`
   1. Normalise image intensities using the range in `opt.int_norm.rng`.
1. `opt.do.write2d`
   1. Write 2D versions.
1. Tidy up output
   1. Assign created filenames to output variable.
   1. `opt.do.go2native`
      1. Save images in native space
   1. If original images were compressed (.nii.gz) then compress the output.
   1. `opt.do.writemat`
      1. Save the orientation matrix as a MATLAB .mat file.
