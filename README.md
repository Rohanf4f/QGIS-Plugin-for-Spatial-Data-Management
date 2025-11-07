# 🗺️ QGIS Plugin for Spatial Data Management  

![QGIS](https://img.shields.io/badge/QGIS-3.16%2B-green?logo=qgis)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![PyQt5](https://img.shields.io/badge/GUI-PyQt5-orange?logo=qt)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📖 Overview  

**Test_Rohan** is a **QGIS plugin** developed to enhance **spatial data management and visualization**.  
It provides a simple yet powerful interface for uploading and viewing multiple shapefiles — including **line, point, and polygon layers** — all within the QGIS environment.  

The plugin emphasizes **user experience**, **error handling**, and **smooth layer control**, making it ideal for GIS professionals and researchers.  

---

## ⚙️ Requirements  

- 🧭 **QGIS 3.x** (Tested on QGIS 3.16 and above)  
- 🐍 **Python 3.x** (Bundled with QGIS)  
- 💠 **PyQt5** (Bundled with QGIS)  
- No additional dependencies required 🚫  

---

## ✨ Features  

✅ **Upload Spatial Layers**  
Upload up to **three shapefiles**: Line, Point, and Polygon.  

✅ **Duplicate Prevention**  
Ensures the same shapefile cannot be uploaded twice.  

✅ **Visibility Control**  
Toggle visibility for each shapefile layer via checkboxes.  

✅ **Robust Error Handling**  
- Alerts if a required file is not selected.  
- Displays warnings for unsupported file types.  
- Prevents duplicate uploads.  

✅ **Instant Layer Visualization**  
Visualize uploaded shapefiles directly in QGIS with one click.  

---

## 🧭 Installation  

1. **Download** the plugin as a `.zip` file.  
2. Open **QGIS** → go to **Plugins → Manage and Install Plugins**.  
3. Click **Install from ZIP**.  
4. Browse to your downloaded `.zip` file.  
5. Click **Install Plugin**.  
6. The plugin will now appear under **QGIS Plugins Menu**.  

---

## 🧑‍💻 Usage  

1. Launch **Test_Rohan** from the **QGIS Plugins Menu**.  
2. Upload your **Line**, **Point**, and **Polygon** shapefiles.  
3. Use the checkboxes to **toggle visibility** for each layer.  
4. Errors will appear in popups if:  
   - A file isn’t selected before visualization.  
   - The same file is uploaded twice.  
   - The file format is unsupported.  

---

## 📂 Sample Data  

🔗 You can use sample shapefiles for testing:  
- `line.shp`  
- `point.shp`  
- `polygon.shp`  

(Place your test data link here, e.g., a Google Drive or GitHub release link.)  

---

## 🚨 Error Handling  

| Error Type | Description |
|-------------|-------------|
| **Duplicate File Upload** | Prevents re-upload of the same shapefile. |
| **Missing File Selection** | Alerts if a file isn’t chosen before visualization. |
| **Unsupported File Format** | Displays popup for invalid file types. |
| **General Errors** | Any other runtime issues are caught and displayed gracefully. |

---

## 📬 Support  

For any questions, feature requests, or issues:  
📧 **Email:** [rohanpatil4002@gmail.com](mailto:rohanpatil4002@gmail.com)  

---

## 👨‍💻 Developer  

**Project:** Test_Rohan – QGIS Spatial Plugin  
**Developer:** Rohan Patil  
**Tech Stack:** QGIS, Python, PyQt5  
**Category:** GIS / Geospatial Visualization  

---

## 🪴 License  

This project is open-source under the **MIT License** — free to use and modify with attribution.  

---

> 💡 _“Empowering GIS users with simplicity, control, and precision — all within QGIS.”_
