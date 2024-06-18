This wiki page presents information about the Planetary CRS Register.

## Versions

### 1.0.0 (2024-06-17)

Updated version of Planetary CRS Register with the following changes:

* Bug fix: For some solar bodies, ographic CRS (where the longitude direction depends on the rotation direction) were created even though the direction was still unknown. This has been corrected to ensure that CRS are not created without this essential information.
* Bug fix: GML support for all WKTs (excepted for Triaxial). This enhances compatibility and interoperability of geospatial data in GML format.
* Skip some CRS: We optimized the generation of Coordinate Reference Systems (CRS) by skipping the generation of projected CRS based on the ocentric ones if we have already generated them for east-oriented ographic CRS. This reduces duplication of CRS.
* Implements OGC proposal: Added "Popular Visualisation Pseudo-Mercator" projection to the list of supported projections. This improvement addresses OGC proposal #5.
* User interface enhancements: Added a page that indicates the formulas used for operations. This new page helps users better understand and verify the calculations performed by the software.

### 0.9.4 (2023-05-22)

Initial version of Planetary CRS Register 
