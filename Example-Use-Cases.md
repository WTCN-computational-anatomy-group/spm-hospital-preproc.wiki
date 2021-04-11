1. [Multi-channel MRI segmentation](#1-multi-channel-mri-segmentation)
1. [Image with label mask](#2-image-with-label-mask)
1. [MRI denoising (requires spm_superres)](#3-mri-denoising-requires-spm_superres)
1. [Multi-channel MRI super-resolution (requires spm_superres)](#4-multi-channel-mri-super-resolution-requires-spm_superres)
1. [Changing the voxel size of a bunch of images](#5-changing-the-voxel-size-of-a-bunch-of-images)

## 1. Multi-channel MRI segmentation

This MATLAB snippet takes as input MR images of multiple sequences and produces images that have been co-registered and resliced. These images are then segmented using the SPM12 unified segmentation routine and native + template (unmodulated) space GM, WM and CSF segmentations are written to disk.
```matlab
% Paths to multi-channel images
paths = {'MRI_T1w.nii', 'MRI_T2w.nii', 'MRI_PDw.nii'};

% Set preprocessing options
opt             = struct;    
opt.dir_out     = 'output'; % Output directory
opt.do.coreg    = true;     % Co-register using NMI
opt.do.reslice  = true;     % Reslice to have same image grids
opt.reslice.ref = 1;        % Reslice to image pth_img(1)
opt.do.segment  = true;     % Enable unified segmentation
% Write GM, WM and CSF segmentations (in native and unmodulated template space)
opt.segment.write_tc            = false(6,4);  
opt.segment.write_tc(1:3,[1 3]) = true;

% Run preprocessing
RunPreproc(paths, opt);
```

## 2. Image with label mask

This MATLAB snippet takes as input an image and a label mask (both as niftis) and produces images that have been: rigidly realigned (to MNI space), cropped of neck and air data, made to have 2 mm isotropic voxel size, and made to have the same field-of-view as the SPM12 atlas. This code could be run on, for example, multiple subjects' images to produce input to some machine learning model.
```matlab
% Path to image and labels
paths = {{'img.nii'}, {'labels.nii'}};

% Set preprocessing options
opt                = struct;    
opt.dir_out        = 'output'; % Output directory
opt.do.real_mni    = true;     % Rigid alignment to MNI
opt.do.crop        = true;     % Remove air data (makes for smaller image)
opt.crop.keep_neck = false;    % Remove also neck (makes for even smaller image)
opt.do.vx          = true;     % Change voxel size
opt.vx.size        = 2;        % What voxel size do you want?
opt.do.bb_spm      = true;     % Make image have same bounding-box as default SPM12 template
  
% Run preprocessing
RunPreproc(paths, opt);
```

## 3. MRI denoising (requires spm_superres)

This MATLAB snippet takes as input an MR image and applies a total variation denoising routine to it.<sup>[2](References#ref2)</sup>
```matlab
% Path to noisy MRI
paths = 'MRI.nii';

% Set preprocessing options
opt            = struct;    
opt.dir_out    = 'output'; % Output directory
opt.do.denoise = true;     % Enabla denoising
    
% Run preprocessing
RunPreproc(paths, opt);
```

## 4. Multi-channel MRI super-resolution (requires spm_superres)

This MATLAB snippet takes as input thick-sliced, multi-channel MR images and applies a super-resolution routine to it;<sup>[2](References#ref2)</sup> producing 1 mm isotropic images on the same grid.
```matlab
% Paths to thick-sliced MRIs
paths = {'MRI_T1w.nii', 'MRI_T2w.nii', 'MRI_PDw.nii'};

% Set preprocessing options
opt             = struct;    
opt.dir_out     = 'output'; % Output directory
opt.do.superres = true;     % Enable super-resolution
    
% Run preprocessing
RunPreproc(paths, opt);
```

## 5. Changing the voxel size of a bunch of images

This MATLAB snippet simply changes the voxel size of multiple image volumes (e.g., MRIs or tissue segmentations), assumed to be located in the same folder. The interpolation order can be changed, here nearest neigbour is used.
```matlab
% Path to images
dir_data = '/path/to/folder/with/images'; % Directory with images
ext      = '.nii';                        % File extension of images
prefix    = 'c';                          % Prefix of image filenames

% Get paths and convert to cell array
paths = spm_select('FPList',dir_data,['^' prefix '.*\' ext '$']);
paths = cellstr(paths);

% Set preprocessing options
opt         = struct;    
opt.dir_out = 'output'; % Output directory
opt.do.vx   = true;     % Enables changing the voxel size
opt.vx.size = 3;        % What output voxel size?
opt.vx.deg  = 0;        % What interpolation order (0: nearest neighbour)?

% Run preprocessing
RunPreproc(paths, opt);
```
