### Notes

* Square brackets contain short and long command line options, separated by a pipe.  Choose only one of the two options, and please do not use the square brackets in the actual command line.
* Angular brackets indicate a flag value, and should not be used in the actual command line.

## Compression

**WARNING: BYPASS encode mode is broken at the moment for lossless encoding. Please do not use this encode mode for lossless encoding!**

### `opj_compress` ....

This program reads in an image of a certain type and converts it to a JPEG 2000 file. `opj_compress` command line options are listed below:

####   `[-h|-help]` 

Print a help message and exit.

####   `[-H|-NumThreads]` <number of threads>

Number of threads used for T1 compression. Default is 8.

####  `[-i|-InputFile] <file>`

Input file. Either this argument or the `[-y|-ImgDir]` argument described below is required. Valid input image extensions are BMP, PGM, PGX, PNG, PNM, PPM, RAW, RAWL, TGA, TIF. For PNG resp. TIF, one needs libpng resp. libtiff. Concerning the BMP format, the coder accepts 24 bits color images and 8 bits (RLE or no-RLE) images. TIF files can have up to 16 bits per component. With RAW or RAWL (RAW Little endian) images, the `[-F|-Raw]` parameter must be used (see below). In the case of raw images with a component depth value between 9 and 16 bits, each component's data must be stored on two bytes (RAW format assumes big endianness, RAWL assumes little endianness) When using this option, the output file must be specified using -`o`.

Note: ICC profiles embedded in TIFF or PNG input files will be read and stored in compressed file.

####  `[-o|-OutputFile] <file>`

Output file. Required when using `[-i|-InputFile]` option. Valid output image extensions are J2K, JP2, J2C.

####  `[-y|-ImgDir] <directory_path>`

Path to the folder where the images to be compressed are stored. Either this argument or the -i argument described above is required. When Image files are in the same directory as the executable it can be indicated by a dot "." argument. When using this option, output format must be specified using `[-O|-OutFor]`. 

####   `[-a|-OutDir]` <output directory>

Output directory where compressed files are stored. Only relevant when the `[-y|-ImgDir]` flag is set. Default: same directory as specified by `[-y|-ImgDir].

####  `[-O|-OutFor] <J2K|J2C|JP2>`

Output format used to compress the images read from the directory specified with `[-y|-ImgDir]`. Required when `[-y|-ImgDir]` option is used. Accepted formats are J2K, J2C, and JP2.

####  `[-F|-Raw] <width>,<height>,<ncomp>,<bitdepth>,{s,u}@<dx1>x<dy1>:...:<dxn>x<dyn>`

Raw input image characteristics. If subsampling is omitted, 1x1 is assumed for all components. Required only if RAW or RAWL input file is provided.

Example of a raw 512x512 image with 4:2:0 subsampling

       -F 512,512,3,8,u@1x1:2x2:2x2

####  `[-A|-RateControlAlgorithm] <0|1>`

Select algorithm used for rate control.
* 0: Bisection search for optimal threshold using all code passes in code blocks. (default; slightly higher PSRN than algorithm 1)
* 1: Bisection search for optimal threshold using only feasible truncation points, on convex hull. Faster than algorithm 0.


####  `[-r|-CompressionRatios] <compression ratio>,<compression ratio>,...`

Compression ratio values (double precision, greater than or equal to one). Each value is a factor of compression, thus 20 means 20 times compressed. Each value represents a quality layer. The order used to define the different levels of compression is important and must be from left to right in descending order. A final lossless quality layer (including all remaining code passes) will be signified by the value 1. Default: 1 single lossless quality layer.

####  `[-q|-Quality] <quality in dB>,<quality in dB>,...`

Quality values (double precision, greater than or equal to zero). Each value is a PSNR measure, given in dB, representing a quality layer. The order used to define the different PSNR values is important and must be from left to right in ascending order. A value of 0 signifies a final lossless quality layer (including all remaining code passes) Default: 1 single lossless quality layer.

####  `[-n|-Resolutions] <number of resolutions>`

Number of resolutions. It corresponds to the `number of DWT decompositions +1`. Default: 6.

####  `[-b|-CodeBlockDim] <cblk width>,<cblk height>`

Code-block size. The dimension must respect the constraint defined in the JPEG-2000 standard (no dimension smaller than 4 or greater than 1024, no code-block with more than 4096 coefficients). The maximum value authorized is 64x64. Default: 64x64.

####  `[-c|PrecinctDims] [<prec width>,<prec height>],[<prec width>,<prec height>],...`

Precinct size. Values specified must be power of 2. Multiple records may be supplied, in which case the first record refers to the highest resolution level and subsequent records to lower resolution levels. The last specified record is right-shifted for each remaining lower resolution levels. Default: `2^15x2^15` at each resolution.

####  `[-t|-TileDim] <tile width>,<tile height>`

Tile size. Default: the dimension of the whole image, thus only one tile.

####  `[-I|-Irreversible]`

Irreversible compression (ICT + DWT 9-7). This option enables the Irreversible Color Transformation (ICT) in place of the Reversible Color Transformation (RCT) and the irreversible DWT 9-7 in place of the 5-3 filter. Default: off.

####  `[-p|-ProgressionOrder]` <progression order>

Progression order. The five progression orders are : LRCP, RLCP, RPCL, PCRL and CPRL. Default: LRCP.

####  `[-w|-cinema2K] <24|48>`

Cinema2K profile.This option generates a codes tream compliant with the DCI specifications for 2K resolution content. The value given is the frame rate, which can be either 24 or 48 fps. The main specifications of the JPEG 2000 Profile-3 (2K Digital Cinema Profile) are:

* Image size = 2048 x 1080 (at least one of the dimensions should match 2048 x 1080)
* Single tile 
* Wavelet transform levels = Maximum of 5
* Wavelet filter = 9-7 filter
* Codeblock size = 32 x 32
* Precinct size = 128 x 128 (Lowest frequency sub-band), 256 x 256 (other sub-bands)
* Maximum Bit rate for entire frame = 1302083 bytes for 24 fps, 651041 bytes for 48fps
* Maximum Bit rate for each color component= 1041666 bytes for 24 fps, 520833 bytes for 48fps
* Tile parts = 3; Each tile part contains data necessary to decompress one 2K color component
* 12 bits per component.

####  `[-x|-cinema4K]`

Cinema4K profile. This option generates a code stream compliant with the DCI specifications for 4K resolution content. A value for frame rate should not be specified - it is set to 24fps. The main specifications of the JPEG 2000 Profile-4 (4K Digital Cinema Profile) are

* Image size = 4096 x 2160 (at least one of the dimensions must match 4096 x 2160)
* Single tile * Wavelet transform levels = Maximum of 6 and minimum of 1
* Wavelet filter = 9-7 filter
* Codeblock size = 32 x 32
* Precinct size = 128 x 128 (Lowest frequency sub-band), 256 x 256 (other sub-bands)
* Maximum Bit rate for entire frame = 1302083 bytes for 24 fps
* Maximum Bit rate for each color component= 1041666 bytes for 24 fps
* Tile parts = 6; Each of first 3 tile parts contains data necessary to decompress one 2K color component, and each of last 3 tile parts contains data necessary to decompress one 4K color component.
* 12 bits per component

####  `[-P|-POC] T<tile number 1>=<res num start>,<comp num start>,<layer num end>,<res num end>,<comp num end>,<progression order>/T<tile number 2>= ...` 

Progression order change. This defines the bounds of resolution, color component, layer and progression order if a progression order change is desired.

Example:

    -POC T1=0,0,1,5,3,CPRL/T1=5,0,1,6,3,CPRL

####  `[-s|-Subsampling] <subX,subY>`

Subsampling factor in X and Y direction, for all components. Currently, this option only enlarges the image canvas and does not not actually reduce the image size. Value higher than 2 can be a source of error ! Default: no subsampling.

####  `[-S|-SOP]`

SOP marker is added before each packet. Default: no SOP.

####  `[-E|-EPH]`

EPH marker is added after each packet header. Default: no EPH.

####  `[-M|-Mode] <value>`

Non-default encode modes. There are 6 modes available:

* BYPASS(LAZY) [1]
* RESET [2]
* RESTART(TERMALL) [4]
* VSC [8] 
* ERTERM(SEGTERM) [16] 
* SEGMARK(SEGSYM) [32] 

If more than one mode is used, the value between `[]` must be added. 
Default: no mode.

    Example : RESTART(4) + RESET(2) + SEGMARK(32) => -M 38

####  `[-u|-TP] <R|L|C>`

Divide packets of every tile into tile-parts. The division is made by grouping Resolutions (R), Layers (L) or Components (C). The type of division is specified by setting the single letter R, L, or C as the value for this flag.

####  `[-R|-ROI] c=<component index>,U=<upshifting value>`

Quantization indices upshifted for a component. 

Warning: This option does not implement the usual ROI (Region of Interest). It should be understood as a "Component of Interest". It offers the possibility to upshift the value of a component during quantization step. The value after c= is the component number [0, 1, 2, ...] and the value after U= is the value of upshifting. U must be in the range [0, 37].

####   `[-d|-ImageOffset] <off_X,off_Y>`

Offset of the image origin. The division in tile could be modified as the anchor point for tiling will be different than the image origin. Keep in mind that the offset of the image can not be higher than the tile dimension if the tile option is used. The two values are respectively for X and Y axis offset. Default: no offset.

####   `[-T|-TileOffset] <off_X,off_Y>`

Offset of the tile origin. Keep in mind that the tile anchor point can not be on the image area. The two values are respectively for X and Y axis offset. Default: no offset.

####   `[-Y|-mct] {0,1,2}`

Specify explicitly if a Multiple Component Transform has to be used. 

* 0: no MCT 
* 1: RGB->YCC conversion 
* 2: custom MCT. 

For custom MCT, `[-m|-CustomMCT]` option has to be used (see below). By default, RGB->YCC conversion is used if there are 3 components or more, no conversion otherwise.

####   `[-m|-CustomMCT] <file>`

Use custom array-based MCT of 32 bit signed values, comma separated, line-by-line no specific separators between lines, no space allowed between values. If this option is used, it automatically sets `[-Y|-mct]` option equal to 2.

####    `[-Q|-CaptureRes] <capture resolution X,capture resolution Y>`

Capture resolution in pixels/metre, in double precision.
These values will override the resolution stored in the input image, if present, unless the special values `<0,0>` are passed in, in which case the image resolution will be used. 

If display resolution is *not* set, as described below, then display resolution will be set equal to capture resolution.

####    `[-D|-DisplayRes] <display resolution X,display resolution Y>`

Display resolution in pixels/metre, in double precision.

####    `[-C|-Comment] <comment>`

Add <comment> in the comment marker segment.

####   `[-g|-PluginPath]` <plugin path>

**(Grok pro)** Path to Grok pro plugin, which handles T1 compression. 
Default search path for plugin is in same folder as `opj_compress` binary

####   `[-G|-DeviceId]` <device ID>

**(Grok pro)** For Grok pro plugin with multi-GPU system. Specifies which single GPU accelerator to run codec on.
If this command line flag is not used, or a value of -1 is passed in, default behaviour is to use all accelerators,
in round robin scheduling.


#### When only the input and output files are specified, the following default option values are used:

    Lossless compression
    1 layer of quality
    1 tile
    Size of precinct 215 x 215 (means 1 precinct)
    Size of code-block 64 x 64
    Number of resolution (i.e. DWT decomposition level) : 6
    No SOP marker in the codestream
    No EPH marker in the codestream
    No sub-sampling in x and y direction
    No mode switch activated
    Progression order : LRCP
    No index file
    No ROI upshifted
    No offset of the origin of the image
    No offset of the origin of the tiles
    Reversible DWT 5-3

## Decompression

## opj_decompress ...

This program reads in a jpeg2000 image and converts it to another image type.

Valid input image extensions are .j2k, .jp2, .j2c and .jpt
Valid output image extensions are .bmp, .pgm, .pgx, .png, .pnm, .ppm, .raw, .tga, .tif .
For PNG resp. TIF the library must have libpng resp. libtiff available.

Note: If there is an embedded ICC profile in the input file, then profile will be stored in output file for
TIFF and PNG formats. For other formats, the profile will be applied.

#### `[-i|-InputFile] <file>`

Input file. Either this argument or the `[a|-ImgDir]` argument described below is required. Valid input image extensions are J2K, JP2, JPC, JPT. When using this option output file must be specified using -o.

####   `[-o|-OutputFile] <file>`

Output file. Required when using `[-i|-InputFile] option. Currently accepts BMP, TIF, RAW, TGA, PGM, PPM, PNM and PGX files. Binary data is written to the file (not ascii). If a PGX filename is given, there will be as many output files as there are components: an index starting from 0 will then be appended to the output filename, just before the `pgx` extension. If a PGM filename is given and there are more than one component, only the first component will be written to the file.

####   `[-y|-ImgDir] <directory_path>`

Path to the folder where the compressed images are stored. Either this argument or the `[-i|-InputFile]` argument described above is required. When image files are in the same directory as the executable, this can be indicated by a dot `.` argument. When using this option, the output format must be specified using `[O|-OutFor]`. The output images are saved in the same folder.

####   `[-a|-OutDir]` <output directory>

Output directory where compressed files are stored. Only relevant when the `[-y|-ImgDir]` flag is set. Default: same directory as specified by `[-y|-ImgDir].


####   `[-O|-OutFor] <format>`

Output format used to decompress the codestreams read from the directory specified with `[-y|-ImgDir]`. Required when `[-y|-ImgDir]` option is used. Currently accepts TIF, RAW, TGA, PGM, PPM, PNM, PGX and BMP format.

####   `[-r|-Reduce] <reduce factor>`

Reduce factor. Set the number of highest resolution levels to be discarded. The image resolution is effectively divided by 2 to the power of the number of discarded levels. The reduce factor is limited by the smallest total number of decomposition levels among tiles.

####   `[-l|-Layer] <layer number>`

Layer number. Set the maximum number of quality layers to decode. If there are fewer quality layers than the specified number, all quality layers will be decoded.

####   `[-d|-DecodeRegion] <x0,y0,x1,y1>`

Decoding area. Set the decoded area. By default the entire image is decoded.

####  `[-c|-Compression]` 

Compress output image data. Currently, this flag is only applicable when output format is set
to `TIF`, and the only currently supported value is 8, corresponding to COMPRESSION_ADOBE_DEFLATE i.e. zip compression. The `zlib` library must be available for this compression setting. Default: 0 - no compression.

####  `[-L|-CompressionLevel]` 

"Quality" of compression. Currently only implemented for `PNG` format. Default - `Z_BEST_COMPRESSION`

####   `[-t|-TileIndex] <tile_number>`

Only decode tile with specified index. Index follows the JPEG2000 convention from top-left to bottom-right. By default all tiles are decoded.

####   `[-p|-Precision] <comp 0 precision>[C|S][,<comp 1 precision>[C|S][,...]]`

Force the precision (bit depth) of components. There must be at least 1 value. There is no limit on the number of values (comma separated, last values ignored if too many values). If there are fewer values than components, the last value is used for the remaining components. If `C` is specified (default), values are clipped. If `S` is specified, values are scaled. A 0 value can be specified (meaning original bit depth).

####   `[-f|-force-rgb]`

Force output image color space to `RGB`. For TIFF or PNG output formats, ICC profile will be applied in this case - normally ICC profile is simply stored in output file.

####   `[-u|-upsample]`

Down-sampled components will be up-sampled to image size.

####   `[-s|-split-pnm]`

Split output components into different files when writing to `PNM`.

####  `[-h|-help]` 

Print a help message and exit.