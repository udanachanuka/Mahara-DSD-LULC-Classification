# Supervised Land Use & Land Cover (LULC) Classification — Mahara DSD

![GIS & Remote Sensing](https://img.shields.io/badge/GIS-Remote%20Sensing-green)
![Data Source](https://img.shields.io/badge/Data-USGS%20Landsat-blue)
![Study Area](https://img.shields.io/badge/Location-Mahara%20DSD%2C%20Sri%20Lanka-orange)

## 1. Project Overview
This project presents a **Supervised Land Use and Land Cover (LULC)** classification for the **Mahara Divisional Secretariat Division (DSD)**, Gampaha District, Sri Lanka, using multi-spectral satellite imagery from USGS Earth Explorer. Beyond pixel-based classification, the workflow converts the raster output into vector polygons, dissolves/organizes classes, applies cartographic boundary smoothing, and documents spatial patterns along with a full interpretation report.

---

## 2. Study Area
- **Administrative Division:** Mahara Divisional Secretariat Division (DSD)
- **District & Province:** Gampaha District, Western Province, Sri Lanka
- **Geographic Context:** Situated in the peri-urban corridor north-east of Colombo, featuring a mix of built-up/urban zones, agricultural and home-garden cultivation, tree/forest cover, bare land, and inland water features.

---

## 3. Data Sources & Specifications
- **Satellite Imagery:** Landsat 7 ETM+ and Landsat 8–9 OLI/TIRS (Collection 2, Level-2)
- **Data Source:** USGS Earth Explorer
- **Image Acquisition Date:** January 1, 2026
- **Classes Mapped:** Water, Forest/Vegetated Area, Cultivated Area, Urban Area/Developed Area, and Bare Land

---

## 4. Workflow & Processing Steps
1. **Data Acquisition & Boundary Clipping:** Downloaded Landsat surface reflectance imagery from USGS Earth Explorer and extracted the study area using the Mahara DSD boundary.
2. **Supervised LULC Classification:** Trained land cover classes and generated the classified LULC raster output (`.tif`).
3. **Raster-to-Polygon Conversion:** Converted the classified raster into vector polygon features and assigned class attributes.
4. **Dissolve & Area Calculation:** Dissolved polygons by class and calculated area statistics across land cover categories.
5. **Polygon Smoothing:** Refined vector boundaries using smoothing for cleaner cartographic presentation.
6. **Spatial Interpretation:** Analyzed spatial distributions and compiled the detailed interpretation report.

---

## 5. Final Map Outputs

### A. Supervised LULC Classification Map
![Supervised LULC Map](Maps/01_LULC_Classification.jpg)

### B. Vector Polygon Map
![LULC Polygon Map](Maps/02_LULC_Polygon.jpg)

### C. Smoothed Polygon Map
![LULC Smooth Polygon Map](Maps/03_LULC_Smooth_Polygon.jpg)

---

## 6. Processing & Area Analysis Screenshots
| Attribute Table (LULC TIF) | Convert to Polygon & Assign Classes |
| :---: | :---: |
| ![Attribute Table](Screenshots/Attribute%20Table%20of%20TIF(LULC).png) | ![Convert Polygon](Screenshots/Convert%20the%20Polygon%20and%20Assign%20the%20classes.png) |

| Dissolve by Classes | Overall Polygon Area | Area of Each Class |
| :---: | :---: | :---: |
| ![Dissolve Classes](Screenshots/Dissolve%20the%20Acording%20to%20classes.png) | ![Overall Area](Screenshots/Overall%20Area%20of%20LULC%20Polygon.png) | ![Class Area](Screenshots/Area%20of%20Each%20Classes.png) |

---

## 7. Spatial Interpretation Report
- **Full Interpretation Document (PDF):** [LULC Interpretation of Mahara DSD](PDF/LULC%20Interpretaion%20of%20Mahara%20DSD.pdf)

> *(Optional: Oyage PDF eke thiyena main points tikath methanata paste karanna puluvan — ethakota link eka click nokarath kattiya kiyawanna gannawa.)*

---

## 8. Repository Contents
- `Maps/` — Final layout maps (`01_LULC_Classification.jpg`, `02_LULC_Polygon.jpg`, `03_LULC_Smooth_Polygon.jpg`)
- `Screenshots/` — Workflow, attribute table, dissolve, and area calculation screenshots
- `PDF/` — Spatial interpretation report for Mahara DSD
- `outputs/` — Spatial/classification output files (`Mahara DSD.shp`, class definitions, schema/metadata)

---

## 9. Author
**Chanuka Udana**  
*Geography & Spatial Science Undergraduate | GIS & Remote Sensing*  
- **GitHub:** [github.com/udanachanuka](https://github.com/udanachanuka)
- **LinkedIn:** [https://www.linkedin.com/public-profile/settings/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_self_edit_contact_info%3B4Yb%2Fy5QuSjCKu%2FhvNvybyg%3D%3D](https://www.linkedin.com/public-profile/settings/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_self_edit_contact_info%3B4Yb%2Fy5QuSjCKu%2FhvNvybyg%3D%3D)
