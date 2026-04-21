Barcode and QR Code Scanner and Localizer
Data Description

This folder contains the input images used to test the project.
The images include examples of QR codes and barcodes captured from product packages,
printed documents, screenshots, or mobile phone photos.

Purpose of the data:
- To evaluate barcode and QR code detection.
- To test localization using bounding boxes or quadrilaterals.
- To verify decoding correctness.

Recommended image characteristics:
- Clear visibility of the code.
- Good lighting conditions.
- Limited blur and noise.
- Different code sizes, positions, and orientations when possible.

Current files included in this folder:
- qr_sample_1.png : QR code sample image.
- qr_sample_2.png : QR code sample image with larger resolution.
- barcode_sample_1.png : Code 128 barcode sample image.

Examples of data that should be included:
- At least one image containing a QR code.
- At least one image containing a barcode.
- Optionally, additional challenging examples with tilt, blur, or background clutter.

Notes:
- These images are used only for academic demonstration and testing.
- If an image was captured personally, it is an original test image.
- If an image was taken from an online source, its source should be cited in the report.
- The current sample images were downloaded from Wikimedia Commons public/example files:
  qr_sample_1.png from File:QRcodeexample.png
  qr_sample_2.png from File:QR Code example.png
  barcode_sample_1.png from File:Barcode 128.png

Repository structure reminder:
- Place all test images in this data folder.
- Keep the Jupyter notebook in the code folder.
- Include the final report PDF in the root of the repository.
