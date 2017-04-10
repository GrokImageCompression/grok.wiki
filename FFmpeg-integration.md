FFmpeg has a native JPEG 2000 encoder/decoder, and it also supports OpenJPEG.
Since Grok is a drop in replacement for OpenJPEG, Grok can be easily integrated 
with FFmpeg as follows:

1. When configuring FFmpeg, use `./configure ... --enable-libopenjpeg ... `
1. When running FFmpeg, use for example `ffmpeg -c:v libopenjpeg -i foo.jp2 bar.tiff`