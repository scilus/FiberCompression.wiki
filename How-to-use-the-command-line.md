**USAGE:**
   
     fibercompression [-h] [--version] input output [-f] [-e <float>]  {-c|-d}


**Where:**

   -c, --compress 

      (required) Flag to compress

     -- OR --

   -d, --decompress
      (required) Flag to decompress

   -h,  --help
      Displays usage information and exits.

   --version
      Displays version information and exits.

   input <string>
      (required)  Input file path (supported formats are .tck, .trk and
      .zfib)

   output <string>
      (required)  Output file path (supported formats are .tck, .trk and
      .zfib)

   -f
      Flag to overwrite existing output file

   -e <float>
      Maximum error in mm (default 0.5)