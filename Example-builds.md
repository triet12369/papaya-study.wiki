**Example builds**

Papaya can be built with omitted functionalities, there are 4 possible builds:

* Minimal: no JQuery and DICOM support. Images loaded will be in the format NIFTI or Base64 encoded.
* No DICOM: no DICOM support, JQuery included
* No JQuery: no JQuery, DICOM support included by Daikon
* Standard: JQuery and DICOM support
* Standard with Atlas: like Standard build but includes Atlas support

Local builds: in addition, we can build Papaya to run locally (with embedded images). Images are in Base64 only.
For our application, I think we should first use the Standard build.