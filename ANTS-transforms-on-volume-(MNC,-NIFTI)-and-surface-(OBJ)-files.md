# RAS file orientation: Display MRI.{mnc,nii.gz}
* x-axis: values increase from left (L) to right (R)
* y-axis: values increase from posterior (P) to anterior (A)
* z-axis: values increase from inferior (I) to superior (S)

<img width="700" src="https://user-images.githubusercontent.com/33006815/115250738-dcff0980-a0f7-11eb-8e09-59beba392165.png">

**Figure:** MRI from _Neudorfer, C., Germann, J., Elias, G. J. B., Gramer, R., Boutet, A., & Lozano, A. M. (2020). A high-resolution in vivo magnetic resonance imaging atlas of the human hypothalamic region. Scientific Data, 7(1), 305._

# RAS file orientation: register MRI.{mnc,nii.gz}

<img width="600" src="https://user-images.githubusercontent.com/33006815/115250936-0c157b00-a0f8-11eb-8357-0786f3cbb194.png">

**Figure:** MRI from _Neudorfer, C., Germann, J., Elias, G. J. B., Gramer, R., Boutet, A., & Lozano, A. M. (2020). A high-resolution in vivo magnetic resonance imaging atlas of the human hypothalamic region. Scientific Data, 7(1), 305._

# Transform Files: MAT, XFM and MNC

* .mat and .xfm files store information in the form of matrices and therefore only contain information on linear transformations
* .mnc or .nii.gz transform files store information in the form of vector fields, and therefore can encode either linear or nonlinear transformations

## Extracting the vector field from a .mat file (ie going from .mat to .mnc):
```
$ antsApplyTransforms -d 3 -t transform.xfm -r reference_MRI.mnc -o [transform.mnc,1] --verbose 
	# -i : this does not take an input
	# -r: template space where voxels are defined (how big they are and how they are oriented in space) 
	# -o [ output.mnc,1 ]: outputs a composite warp field (combination of several warp fields)
```
# Transform files (XFM, MNC or NIIGZ) on volumes (MNC, NIIGZ) or surface (OBJ)

## MNC volume files: 
* positive scaling (XFM or MNC transform) shrinks the volume
* translations (XFM or MNC transform) applied along +L +P +S
## NIIGZ volume files:
* positive scaling (XFM or NIIGZ transform) shrinks the volume (same as for MNC files)
* translations (XFM or NIIGZ transform) applied along +R +A +I (inverse of LPS)
## OBJ surface files
* positive scaling (XFM, MNC or NIIGZ transform) increases the surface (whether you apply the transform via `ants_transform_objects.sh` OR `ants_transform_objects_RAS_LPS_convert.sh`)
* translations (XFM, MNC or NIIGZ transform) applied along +L +P +S with `ants_transform_objects_RAS_LPS_convert.sh` and +R +A +S with `ants_transform_objects.sh`

See below for visual proof.

# Create sphere volume and surface files
The sphere volume (MNC format) and surface files (OBJ) will be used for downstream testing. Note that <referenceMRI>.mnc is needed to define the voxels (size and direction) of the spherical volume.

## Create surface file
1. create a sphere in Meshlab, save as .stl
2. convert .stl to .obj:
```
python vtk_meshconvert.py -i sphere.stl -a -o sphere.obj
```

## Create volume files (the following functions are MNC-specific)
```
scan_object_to_volume <referenceMRI>.mnc sphere.obj sphere_volume.mnc
ImageMath 3 sphere_volume.mnc FillHoles sphere_volume.mnc 2
ExtractRegionFromImage 3 sphere_volume.mnc sphere_volume.mnc 1
ImageMath 3 sphere_volume.mnc PadImage sphere_volume.mnc 10

# convert fo NIFTI
mnc2nii sphere_volume.mnc 
gzip sphere_volume.nii 
```
<img width="700" alt="vol_surf" src="https://user-images.githubusercontent.com/33006815/115251448-9231c180-a0f8-11eb-8010-f703bb880215.png">

**Figure:** sphere surface (green) and volume (white) (`Display sphere_volume.mnc sphere.obj`)

# Transform Files on MNC Volume
## Scale along the x-axis
```
param2xfm -scale 2 1 1 scale.xfm
antsApplyTransforms -d 3 -t scale.xfm -r sphere_volume.mnc -o [scale.mnc,1] --verbose 

# XFM Transform on MNC Volume:
antsApplyTransforms -d 3 -i sphere_volume.mnc -r sphere_volume.mnc -t scale.xfm -o sphere_volume_scaleXFM.mnc

# MNC Transform on MNC Volume:
antsApplyTransforms -d 3 -i sphere_volume.mnc -r sphere_volume.mnc -t scale.mnc -o sphere_volume_scaleMNC.mnc
```
Both the XFM transform and MNC transform perform the inverse operation on the MNC file: they shrink the sphere by a factor of 2, along the x-axis. You obtain the same results if you scale along the y-axis (-scale 1 2 1 …) or along the z-axis (-scale 1 1 2…).

<img width="700" alt="scale_x_MNC" src="https://user-images.githubusercontent.com/33006815/115252020-171cdb00-a0f9-11eb-97bd-3b929af6223c.png">

**Figure:** scale along the x-axis (`register sphere_volume.mnc  sphere_volume_scaleXFM.mnc sphere_volume_scaleMNC.mnc`)

## Translations along the x-, y- and z- axes
```
param2xfm -translation 2 0 0 translation.xfm # along the x axis
antsApplyTransforms -d 3 -t translation.xfm -r sphere_volume.mnc -o [translation.mnc,1] --verbose 

# XFM Transform on MNC Volume:
antsApplyTransforms -d 3 -i sphere_volume.mnc -r sphere_volume.mnc -t translation.xfm -o sphere_volume_translationXFM.mnc

# MNC Transform on MNC Volume:
antsApplyTransforms -d 3 -i sphere_volume.mnc -r sphere_volume.mnc -t translation.mnc -o sphere_volume_translationMNC.mnc
```
Just as is the case with scaling, translations perform the inverse operation on MNC files. Translations in the +x direction move the sphere to the left; translations in the +y direction move the sphere to the posterior direction; translations along the +z move the sphere to the inferior direction.


<img width="700" alt="translation_x_MNC" src="https://user-images.githubusercontent.com/33006815/115253899-d7ef8980-a0fa-11eb-9f14-025a3d0186dd.png">

**Figure:** left translation along the x-axis (`register sphere_volume.mnc sphere_volume_translationXFM.mnc sphere_volume_translationMNC.mnc`)


<img width="700" alt="translation_y_MNC" src="https://user-images.githubusercontent.com/33006815/115253945-e342b500-a0fa-11eb-8513-80055a3de93e.png">

**Figure:** posterior translation along the y-axis (same steps as above, but replace `translation 2 1 1` with `translation 1 2 1`)


<img width="700" alt="translation_z_MNC" src="https://user-images.githubusercontent.com/33006815/115254065-fd7c9300-a0fa-11eb-8e01-1d9f46fa861d.png">

**Figure:** inferior translation along the z-axis (same steps as above, but replace `translation 2 1 1` with `translation 1 1 2`)

# Transform Files on NII.GZ Volume
## Scale along the x-axis
```
param2xfm -scale 2 1 1 scale.xfm
antsApplyTransforms -d 3 -t scale.xfm -r sphere_volume.nii.gz -o [scale.nii.gz,1] --verbose

# XFM Transform on NII.GZ Volume:
antsApplyTransforms -d 3 -i sphere_volume.nii.gz -r sphere_volume.nii.gz -t scale.xfm -o sphere_volume_scaleXFM.nii.gz

# NII.GZ Transform on NII.GZ Volume:
antsApplyTransforms -d 3 -i sphere_volume.nii.gz -r sphere_volume.nii.gz -t scale.nii.gz -o sphere_volume_scaleNIIGZ.nii.gz
```
Both the XFM transform and NII.GZ transform perform the inverse operation on the NII.GZ file: they shrink the sphere by a factor of 2, along the x-axis. You obtain the same results if you scale along the y-axis (-scale 1 2 1 …) or along the z-axis (-scale 1 1 2…).

<img width="700" alt="scale_x_NIIGZ" src="https://user-images.githubusercontent.com/33006815/115254786-b04cf100-a0fb-11eb-97b8-afb9fe830de6.png">

**Figure:** scale along the x-axis (`register sphere_volume.nii.gz  sphere_volume_scaleXFM.nii.gz sphere_volume_scaleNIIGZ.nii.gz`)

## Translation along the x-, y- and z- axes
```
param2xfm -translation 2 0 0 translation.xfm # x-axis
antsApplyTransforms -d 3 -t translation.xfm -r sphere_volume.nii.gz -o [translation.nii.gz,1] --verbose

# XFM Transform on NII.GZ Volume:
antsApplyTransforms -d 3 -i sphere_volume.nii.gz -r sphere_volume.nii.gz -t translation.xfm -o sphere_volume_translationXFM.nii.gz

# NII.GZ Transform on NII.GZ Volume:
antsApplyTransforms -d 3 -i sphere_volume.nii.gz -r sphere_volume.nii.gz -t translation.nii.gz -o sphere_volume_translationNIIGZ.nii.gz
```
Unlike the case with scaling, translations perform the forward operation on NII.GZ files along the x- and y-axes. Translations in the +x direction move the sphere to the right; translations in the +y direction move the sphere to the anterior direction; translations along the +z move the sphere to the inferior direction.

<img width="700" alt="translation_x_NIIGZ" src="https://user-images.githubusercontent.com/33006815/115255030-e4281680-a0fb-11eb-87c4-52da8741b18c.png">

**Figure:** right translation along the x-axis (`register sphere_volume.nii.gz  sphere_volume_translationXFM.nii.gz sphere_volume_translationNIIGZ.nii.gz`)

<img width="700" alt="translation_y_NIIGZ" src="https://user-images.githubusercontent.com/33006815/115255114-f43ff600-a0fb-11eb-916c-74d7ca91a895.png">

**Figure:** anterior translation along the y-axis (same steps as above, but replace `translation 2 1 1` with `translation 1 2 1`)

<img width="700" alt="translation_z_NIIGZ" src="https://user-images.githubusercontent.com/33006815/115255173-002bb800-a0fc-11eb-91da-bc1e5fe5c0a4.png">

**Figure:** inferior translation along the z-axis (same steps as above, but replace `translation 2 1 1` with `translation 1 1 2`)



# Transform Files on OBJ surface
## Scaling along the x-axis
```
param2xfm -scale 2 1 1 scale.xfm
antsApplyTransforms -d 3 -t scale.xfm -r sphere_volume.mnc -o [scale.mnc,1] --verbose 
antsApplyTransforms -d 3 -t scale.xfm -r sphere_volume.nii.gz -o [scale.nii.gz,1] --verbose

# XFM Transform on OBJ Surface, using ants_transform_objects.sh
./../ants_transform_objects.sh sphere.obj scale.xfm sphere_scaleXFM.obj

# MNC Transform on OBJ Surface, using ants_transform_objects.sh
./../ants_transform_objects.sh sphere.obj scale.mnc sphere_scaleMNC.obj

# NII.GZ Transform on OBJ Surface, using ants_transform_objects.sh
./../ants_transform_objects.sh sphere.obj scale.nii.gz sphere_scaleNIIGZ.obj

# XFM Transform on OBJ Surface, using ants_transform_objects_RAS_LPS_convert.sh
./../ants_transform_objects_RAS_LPS_convert.sh sphere.obj scale.xfm sphere_scaleXFM_RAS_LPS.obj

# MNC Transform on OBJ Surface, using ants_transform_objects_RAS_LPS_convert.sh
./../ants_transform_objects_RAS_LPS_convert.sh sphere.obj scale.mnc sphere_scaleMNC_RAS_LPS.obj

# NII.GZ Transform on OBJ Surface, using ants_transform_objects_RAS_LPS_convert.sh
./../ants_transform_objects_RAS_LPS_convert.sh sphere.obj scale.nii.gz sphere_scaleNIIGZ_RAS_LPS.obj
```
ALL of the above transforms perform the forward operation on the OBJ surface (ie the inverse of what they do to the MNC and NIFTI volumes): the sphere radius is doubled falong the x-axis. You obtain the same results if you scale along the y-axis (-scale 1 2 1 …) or along the z-axis (-scale 1 1 2…).

<img width="700" alt="scale_x_obj" src="https://user-images.githubusercontent.com/33006815/115465279-5c760100-a1fc-11eb-98d8-406c1a896924.png">

**Figure:** Original sphere (green) and transformed sphere (orange, doubled along the x-axis for any one of the 6 transforms above) (`Display sphere.obj sphere_scale*obj`)

## Translating along the x-axis
```
param2xfm -translation 2 0 0 translation.xfm
antsApplyTransforms -d 3 -t translation.xfm -r sphere_volume.mnc -o [translation.mnc,1] --verbose 
antsApplyTransforms -d 3 -t translation.xfm -r sphere_volume.nii.gz -o [translation.nii.gz,1] --verbose

# XFM Transform on OBJ Surface, using ants_transform_objects.sh
./../ants_transform_objects.sh sphere.obj translation.xfm sphere_translationXFM.obj

# MNC Transform on OBJ Surface, using ants_transform_objects.sh
./../ants_transform_objects.sh sphere.obj translation.mnc sphere_translationMNC.obj

# NII.GZ Transform on OBJ Surface, using ants_transform_objects.sh
./../ants_transform_objects.sh sphere.obj translation.nii.gz sphere_translationNIIGZ.obj

# XFM Transform on OBJ Surface, using ants_transform_objects_RAS_LPS_convert.sh
./../ants_transform_objects_RAS_LPS_convert.sh sphere.obj translation.xfm sphere_translationXFM_RAS_LPS.obj

# MNC Transform on OBJ Surface, using ants_transform_objects_RAS_LPS_convert.sh
./../ants_transform_objects_RAS_LPS_convert.sh sphere.obj translation.mnc sphere_translationMNC_RAS_LPS.obj

# NII.GZ Transform on OBJ Surface, using ants_transform_objects_RAS_LPS_convert.sh
./../ants_transform_objects_RAS_LPS_convert.sh sphere.obj translation.nii.gz sphere_translationNIIGZ_RAS_LPS.obj
```
The XFM, MNC and NII.GZ transforms all perform the forward operation of moving the OBJ surface to the right, when applied with `ants_transform_objects.sh` (see below). As expected, the XFM, MNC and NII.GZ transforms all perform the inverse operation of moving the OBJ surface to the left, when applied with `ants_transform_objects_RAS_LPS_convert.sh` (see below).

<img width="500" alt="translation_x_RAS" src="https://user-images.githubusercontent.com/33006815/115467106-fb9bf800-a1fe-11eb-9915-53fe3274d98e.png">
<img width="500" alt="translation_x_LPS" src="https://user-images.githubusercontent.com/33006815/115467126-02c30600-a1ff-11eb-9c07-1161528fa7d9.png">

**Figure:** Original sphere (green), translated to the right when applied with `ants_transform_objects.sh` (top, yellow) or to the left when applied with `ants_transform_objects_RAS_LPS_convert.sh` (bottom, yellow)

## Translating along the y-axis
Replacing `param2xfm -translation 2 0 0` above with `param2xfm -translation 0 2 0`, you obtain similar results as to the ones for the translation along the x-axis. The XFM, MNC and NII.GZ transforms all perform the forward operation of moving the OBJ surface in the anterior direction, when applied with `ants_transform_objects.sh` (see below). As expected, the XFM, MNC and NII.GZ transforms all perform the inverse operation of moving the OBJ surface in the posterior direction, when applied with `ants_transform_objects_RAS_LPS_convert.sh` (see below).

<img width="450" alt="translation_y_RAS" src="https://user-images.githubusercontent.com/33006815/115466696-6ef13a00-a1fe-11eb-9e50-e719fa0ed7e8.png">
<img width="450" alt="translation_y_LPS" src="https://user-images.githubusercontent.com/33006815/115466725-76184800-a1fe-11eb-9e2e-2541eb00e736.png">

**Figure:** Original sphere (green), translated in the anterior direction when applied with `ants_transform_objects.sh` (top, yellow) or to the posterior direction when applied with `ants_transform_objects_RAS_LPS_convert.sh` (bottom, yellow)

## Translating along the z-axis
Replacing `param2xfm -translation 2 0 0` above with `param2xfm -translation 0 0 2`, you obtain similar results as to the ones for the translation along the x-axis. The XFM, MNC and NII.GZ transforms all perform the forward operation of moving the OBJ surface in the anterior direction, when applied with `ants_transform_objects.sh` (see below). As expected, the XFM, MNC and NII.GZ transforms all perform the inverse operation of moving the OBJ surface in the posterior direction, when applied with `ants_transform_objects_RAS_LPS_convert.sh` (see below).

<img width="512" alt="translation_z" src="https://user-images.githubusercontent.com/33006815/115467160-0fdff500-a1ff-11eb-8b14-3cb9be690ed2.png">

**Figure:** Original sphere (green), translated to the superior direction when applied with either or `ants_transform_objects.sh` (top, yellow) `ants_transform_objects_RAS_LPS_convert.sh` (bottom, yellow)