Welcome to the B<sub>0</sub> field mapping for Siemens 3T Prisma scanner wiki!


# B<sub>0</sub> field mapping
## **1. Introduction:**


B<sub>0</sub> field mapping for Siemens 3T Prisma scanner using Siemens predefined gre_field_map pulse sequence and available FSL tools is outlined.
The Siemens predefined field mapping pulse sequence, required protocol, and necessary FSL tools for the field map reconstruction are described. 

## **2. B<sub>0</sub> field map data acquisition:**

Any multi-echo gradient echo pulse sequence can be used for the B<sub>0</sub> field mapping. However, Siemens predefined pulse sequence (i.e. gre_field_map) can be easily employed for this purpose.
Siemens pulse sequence, collects two sets of images at two different echo times TE1 and TE2 (i.e. by default with a 2.46ms echo time difference) per scan. Field map data from the Siemens pulse sequence takes the form of one phase difference map, and two magnitude images, one for each echo time.

The generated phase difference map can be directly used on the console for qualitative analysis. For quantitative analyses, such as EPI image un-distortion, the generated phase difference map needs to be post-processed (e.g. through the available FSL tools) to extract the correctly calibrated field map in units of rad/s.

The magnitude images are also used for brain extraction (i.e. filtering the background noise), as a part of the field map reconstruction process.

Below, the simple schematic of the gre_field_map pulse sequence's timing diagram is shown:
<img width="739" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/f219c997-5966-466c-bbe7-9d73703e10a0">

## **3. Example protocol:**
An example protocol is provided:

<img width="963" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/74cf6318-f198-4bf1-bc02-c08da1e54887">


## **4. Scaled B<sub>0</sub> field map reconstruction using FSL tools:**
The B<sub>0</sub> field map reconstruction process is explained step-by-step:

<img width="543" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/df27b7cc-f3e8-4b60-869c-6c61f9d0ab6b">

<img width="547" alt="image" src="https://github.com/Lin-Brain-Lab/B0-Field-Mapping-for-Siemens-3T-Prisma-scanner/assets/152513951/d77e26b7-30a1-43d0-b2d8-2cac8e3dbc94">

## **5. In vivo example:**
Example in vivo images/maps are presented from the suggested protocol above:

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

## **6. References:**

(1) https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide

(2) https://ece-classes.usc.edu/ee591/library/Pauly-FieldMaps.pdf

(3) https://mriquestions.com/how-to-map-bo.html
