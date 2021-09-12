We expect the setup, where the center of the volume of interest is a reference point, normally identified with the zero of the world coordinates. 

In the situation, where user needs a setup, where the zero of word coordinates is not at the center of volume, he or she needs to specify the coordinates of the center of the volume in the world coordinates.

```
    --volume-centerx FLOAT:FLOAT in [-10000 - 10000] Needs: --volume-centery --volume-centerz
                                `X coordinate of the volume center in mm, defaults to 0.00.
    --volume-centery FLOAT:FLOAT in [-10000 - 10000] Needs: --volume-centerx --volume-centerz
                                `Y coordinate of the volume center in mm, defaults to 0.00.
    --volume-centerz FLOAT:FLOAT in [-10000 - 10000] Needs: --volume-centerx --volume-centery
                                `Z coordinate of the volume center in mm, defaults to 0.00.
```
By this mechanism it is possible to reconstruct the volume outside the zero of the world coordinates, that is usually connected with the center of rotation.

The geometry model of the most of the projectors expects that the rotation axis is parallel with the $x_3$ axis of the world coordinates, that the detector cells are rectangle shaped with the dimensions $\chi_1$ and $\chi_2$ and $\chi_2$ is parallel wit the $x_2$.

# Example geometry setup
We use available tools to download and use a publicly available CT volume to demonstrate typical geometry setup and basic work with the tool.
First I selected the dataset from [Cancer imaging archive](https://public.cancerimagingarchive.net/) containing a brain CT scan, ID TCGA-19-1787.
Using the procedure described on their pages, I have downloaded the set of DICOM files related to this dataset. Because for the purpose of this example, I intend to transform this dataset into the raw format, that can be used by the tool, I would like to mention, that these data are published under the terms of Creative Commons Attribution 3.0 Unported License (http://creativecommons.org/licenses/by/3.0/) and the [following terms](License-to-use-TCGA-GBM-collection-or-derived-patient-data-(Example-CT-scan)). This licencing apply to any user even the user of the derived data, which I publish here in scope of this demonstration. This demonstration shall show the work with the dataset I am not affiliated with anyhow.

From the DICOM header we can see that it is a scan on SIEMENS Sensation Cardiac 64 CT machine. It contains 124 slices with the thickness of 1.5mm of the dimension 512x512, the voxel sizes are (0.64453125mm, 0.64453125mm, 1.5mm). To work with such data in the KCT, we first need to convert it to the raw format called DEN that is used by KCT. I will convert these data first to the numpy.ndarray and then in turn to the DEN format, because this kind of conversion is possible by means of KCT_denpy package.

 I have a tool how to convert given numpy.ndarray to the DEN format. First step is to rename the input forlder with dicoms to something without spaces in the directory name, so the *.dcm files will be in the directory named "DICOM".






