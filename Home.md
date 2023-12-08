Welcome to the B0 field mapping for Siemens 3T Prisma scanner wiki!


# B0 field mapping
## **1. Introduction:**


B0 field mapping for Siemens 3T Prisma scanner using Siemens predefined gre_field_map pulse sequence and available FSL tools is outlined.
The Siemens predefined field mapping pulse seuqnece, required protocol, and necessary FSL tools for the field map reconstruction are described. 

----------------------------------------------------------------------------------------------------------------------------------------------
## **2. Field map data acquisition:**

Any multi-echo gradient echo pulse sequence can be used for the B0 field mapping. However, Siemens predefined pulse sequence (i.e. gre_field_map) can be easily employed for this purpose.
Siemens pulse sequence, collects two sets of images at two different echo times TE1 and TE2 (i.e. by default with a 2.46ms echo time difference) per scan. Field map data from the Siemens pulse sequence takes the form of one phase difference map, and two magnitude images, one for each echo time.

The generated phase difference map can be directly used on the console for qualitative analysis. For quantitative analyses, such as EPI image un-distortion, the generated phase difference map needs to be post-processed (e.g. through the available FSL tools) to extract the correctly calibrated field map in units of rad/s.

The magnitude images are also used for brain extraction (i.e. filtering the background noise), as a part of the field map reconstruction process.

Below, the simple schematic of the gre_field_map pulse sequence's timing diagram is shown:
<img width="739" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/f219c997-5966-466c-bbe7-9d73703e10a0">

----------------------------------------------------------------------------------------------------------------------------------------------## **3. Suggested protocol:**

<img width="600" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/57535f8d-eaea-46b5-a9cc-e4f2a02077b7">
<img width="609" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/393e01b3-5cf6-46a8-91d9-78378680a315">

----------------------------------------------------------------------------------------------------------------------------------------------
## **4. Scaled B0 map reconstruction using FSL tools:**
<img width="543" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/df27b7cc-f3e8-4b60-869c-6c61f9d0ab6b">

<img width="547" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/d77e26b7-30a1-43d0-b2d8-2cac8e3dbc94">

----------------------------------------------------------------------------------------------------------------------------------------------
## **5. References:**

(1) https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide

(2) https://ece-classes.usc.edu/ee591/library/Pauly-FieldMaps.pdf
