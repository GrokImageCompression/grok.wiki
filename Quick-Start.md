## Sample Command Line Arguments

## Encode

#### lossless encode of single TIFF image (lossless is default)
`$ opj_compress -i FOO.tif -o BAR.jp2 -OutFor jp2`
#### DCI cinema encode at 24 FPS, applied to folder FOO of TIFF images, output stored in jp2 format in folder BAR
`$ opj_compress -ImgDir FOO -OutDir BAR -OutFor jp2 -cinema2K 24`



## Decode

#### decompress folder FOO of jp2 images, output to TIFF format in folder BAR
`$ opj_decompress -ImgDir FOO -OutFor tif -OutDir BAR`




