Shaspect automatically re-signs assemblies, which have aspects and are signed, during the build process.

It supports both types of key files: `.snk` and `.pfx`. For `.pfx` it's required the certificate to be imported on the machine. Another option is to extract `.snk` file the `.pfx` one and simply put it at the same location where the `.pfx` file is.
