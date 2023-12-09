Welcome to the B<sub>0</sub> field mapping for Siemens 3T Prisma scanner wiki!


# B<sub>0</sub> field mapping
## **1. Introduction:**


B<sub>0</sub> field mapping for Siemens 3T Prisma scanner using Siemens predefined _gre_field_map_ pulse sequence and available FSL tools is outlined. The Siemens _gre_field_map_ pulse sequence is introduced, and B<sub>0</sub> field map reconstruction procedure through _fsl_prepare_fieldmap_ GUI is described. For this purpose, an example protocol is provided, and in vivo examples are presented. The presented data on this page can also be found at the bottom of the page in the form of Nifti files.

***

## **2. B<sub>0</sub> field map data acquisition:**

Any multi-echo gradient echo pulse sequence can be used for the B<sub>0</sub> field mapping. However, Siemens predefined pulse sequence (i.e. _gre_field_map_) can be easily employed for this purpose.
Siemens pulse sequence, collects two sets of images at two different echo times TE1 and TE2 (i.e. by default with a 2.46ms echo time difference) per scan. Field map data from the Siemens pulse sequence takes the form of one phase difference map, and two magnitude images, one for each echo time.

The generated phase difference map can be directly used on the console for qualitative analysis. For quantitative analyses, such as EPI image un-distortion, the generated phase difference map needs to be post-processed (e.g. through the available FSL tools) to extract the correctly calibrated field map in units of rad/s.

The magnitude images are also used for brain extraction (i.e. filtering the background noise), as a part of the field map reconstruction process.

Below, the timing diagram of the _gre_field_map_ pulse sequence is depicted:
<img width="739" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/f219c997-5966-466c-bbe7-9d73703e10a0">

***

## **3. Scaled B<sub>0</sub> field map reconstruction using FSL:**
To reconstruct the B<sub>0</sub> field map through the _fsl_prepare_fieldmap_ GUI, following inputs are required:

1. Phase difference map
1. Brain extracted magnitude image
1. Difference of Echo Times in ms (i.e. default is usually 2.46ms on Siemens)


The reconstruction process is described step-by-step:

**Step 1:**
Get the magnitude and phase difference Dicom images off the scanner, and convert them to Nifti files (i.e. *.nii.gz).

**Step 2:**
Note the difference of echo times from the console in ms.

**Step 3:**
Use the best looking magnitude image, and brain extract it (i.e. mask the background noise) through FSL Bet by typing _bet_gui_ in the command line:

<img width="602" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/d6330e9d-9f75-4cee-ad4a-fcba78be7607">

Brain extraction of the magnitude image is very important and must be tight - that is, it must exclude all non-brain voxels and any voxels with only a small partial volume contribution. The reason for this is that these areas are normally very noisy in the phase image.

**Step 4:**
Through the command line, type _fsl_prepare_fieldmap_gui_, and upload the phase difference map, brain extracted magnitude data, and the difference of the echo times in ms, and set the name and location of the output file, as desired:

<img width="478" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/67361410-6f29-4605-aadf-4197aae0ef2d">

***

## **4. Example protocol:**
The sample in vivo data presented on this page were acquired using the following protocol:

<img width="963" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/74cf6318-f198-4bf1-bc02-c08da1e54887">

***

## **5. In vivo example:**

### 5.1. Magnitude images from TE1:
![Mag_TE1](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/9b5b6a10-5ef5-4f84-b075-6c1293a4d91a)
### 5.2. Magnitude images from TE2:
![Mag_TE2](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/dc297b19-2fb5-4ce9-8c12-5b685eda65fb)
### 5.3. Phase difference map:
![Phase difference](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/dccc24a8-41d2-425e-ac69-f32e2dcb4330)
### 5.4. Brain extracted magnitude images from TE1:
![Mag_TE1 (brain extracted)](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/3ba41dfc-60ad-4d97-a2ed-4f1178fc5045)
### 5.5. B<sub>0</sub> field map in rad/s:
![Field map (rad:sec)](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/20a7df68-79d9-4803-86c0-6060dab21ac0)

***

## **6. References:**

(1) https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide

(2) https://ece-classes.usc.edu/ee591/library/Pauly-FieldMaps.pdf

(3) https://mriquestions.com/how-to-map-bo.html

***

## **7. The presented data:**
[Mag_TE1.nii.gz](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/files/13625613/Mag_TE1.nii.gz)

[Mag_TE2.nii.gz](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/files/13625614/Mag_TE2.nii.gz)

[PH.nii.gz](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/files/13625615/PH.nii.gz)

[Mag_TE1_brain.nii.gz](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/files/13625617/Mag_TE1_brain.nii.gz)

[FieldMap.nii.gz](https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/files/13625618/FieldMap.nii.gz)




