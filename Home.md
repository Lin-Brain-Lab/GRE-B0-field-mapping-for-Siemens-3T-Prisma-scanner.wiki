# GRE B<sub>0</sub> field mapping
## **1. Introduction**

B<sub>0</sub> field mapping for Siemens 3T Prisma scanner using Siemens _gre_field_mapping_ pulse sequence and available FSL tools is outlined. The Siemens _gre_field_mapping_ pulse sequence is introduced, and B<sub>0</sub> field map reconstruction procedure through _fsl_prepare_fieldmap_ GUI is described. An example protocol is provided, and an in vivo example is presented. 

***

## **2. Data acquisition for B<sub>0</sub> field mapping**

Any multi-echo gradient echo pulse sequence can be used for the B<sub>0</sub> field mapping. However, Siemens predefined _gre_field_mapping_ pulse sequence can be easily employed for this purpose.

Siemens pulse sequence, collects two similar sets of images at two different echo times TE1 and TE2 (i.e. by default with a 2.46ms time difference) per scan. Field map data from the Siemens pulse sequence takes the form of one phase difference map, and two magnitude images, one for each echo time.

The generated phase difference map can be directly used on the console for qualitative analysis. For quantitative analyses, such as EPI image un-distortion, the generated phase difference map needs to be post-processed to extract the correctly calibrated B<sub>0</sub> field map in units of rad/s. For this purpose, _fsl_prepare_fieldmap_ can be employed.

The magnitude images are also used for brain extraction (i.e. filtering the background noise), as a part of the field map reconstruction process.

Below, the timing diagram of the _gre_field_mapping_ pulse sequence is depicted:
<img width="739" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/f219c997-5966-466c-bbe7-9d73703e10a0">

***

## **3. Scaled B<sub>0</sub> field map reconstruction using FSL**
To reconstruct the B<sub>0</sub> field map through the _fsl_prepare_fieldmap_ GUI, following inputs are required:

1. Phase difference map
1. Noise reduced brain extracted magnitude image
1. Difference of echo times in ms


The reconstruct the B<sub>0</sub> field map:

**Step 1:**
Get the magnitude and phase difference Dicom images off the scanner, and convert them to Nifti files (i.e. *.nii.gz).

**Step 2:**
Note the difference of echo times from the console in ms.

**Step 3:**
Use the best looking magnitude image, and brain extract it (i.e. to mask the background noise) through the FSL Bet by typing _bet_gui_ in the command line:

<img width="424" alt="image" src="https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/5e38eb89-2b7e-412b-b933-28c1a5397279">


Brain extraction of the magnitude image is very important and must be tight - that is, it must exclude all non-brain voxels and any voxels with only a small partial volume contribution. The reason for this is that these areas are normally very noisy in the phase image.

**Step 4:**
To remove the noisy edges from the brain extracted magnitude image from step 3, run:

    fslmaths PATH/NoisyBrainExtracted.nii.gz -ero PATH/NoiseReducedBrainExtracted.nii.gz

**Step 5:**
Through the command line, type _fsl_prepare_fieldmap_gui_, and upload the phase difference map data, noise reduced brain extracted magnitude images data from step 4, and the difference of the echo times in ms, and set the name and location of the output file, as desired:

<img width="481" alt="image" src="https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/c9e2ba4f-00ed-4fd5-8c25-857f6e8681b8">

***

## **4. Protocol**
The in vivo data presented in 5 was acquired using the following protocol:

<img width="963" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/74cf6318-f198-4bf1-bc02-c08da1e54887">

***

## **5. In vivo example**

To demonstrate the outlined approach, sample in vivo axial brain slices (i.e. magnitude and phase difference maps) from a healthy female volunteer acquired with the Siemens _gre_field_mapping_ pulse sequence, as well as, the reconstructed B<sub>0</sub> field maps using _fsl_prepare_fieldmap_ are presented:
 
<img width="1106" alt="image" src="https://github.com/Lin-Brain-Lab/B0-field-mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/46c18860-2b11-4d6c-a5af-34171ad2bc8a">

***

## **6. Input data:**


[Mag_e1.nii.gz](https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/files/13968625/Mag_e1.nii.gz)

[Mag_e2.nii.gz](https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/files/13968626/Mag_e2.nii.gz)

[ph.nii.gz](https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/files/13968627/ph.nii.gz)


***

## **7. References**
1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
1. https://ece-classes.usc.edu/ee591/library/Pauly-FieldMaps.pdf
1. https://mriquestions.com/how-to-map-bo.html

