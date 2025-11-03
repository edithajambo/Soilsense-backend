This is the backend API for **Soilsense**, a soil sampling and crop recommendation app.It allows mobile and web apps to :
- Record Soil samples with GPS coordinates 
- Analyse nutrient levels (Nitrogen, Phosphorus, Potassium, PH, organic matter 
- Provide crop recommendation based on soil composition 
- Generate PDF reports for farmers or agronomists 

##Features

**Soil Sample Management**: Add, view and store soil Samples.
**Crop recommendation**: Suggest crops suitable for current soil nutrient and PH levels.
**GPS integration**: stores latitude and longitude of each soil sample.
**PDF Report Generation**:Export soil data and recommendations in a printable PDF.
**Cloud Ready**: Ready to deploy on services like Render.com or Railway.

## Tech Stack
**Backend**: Python, Fast API
**Database**: SQLite/SQLModel 
**PDF Reports**: ReportLap
**APIs**REST API end points

## Installation & Run (Local)
Clone the repo:
'''bash
git clone https://GitHub.com/YOUR_ USERNAME Soilsense_backend.git
cd soilsense _backend

