# Building Project Prediction System - V9 Final

## What is fixed in this version
- Removed the extra small image from the homepage.
- Added the SPbSTU building photo as the top hero background.
- Added a Start New Project / Clear Form button after prediction.
- Removed debug Matplotlib text from the PDF report tab.
- Added English/Russian language selector. English is default.
- Added USD/RUB display selector. USD is default. RUB uses a user-entered exchange rate.
- Model calculation remains unchanged and uses the uploaded BuildingPredictor logic.
- PDF report includes green styling, university logo, and embedded graphs.

## Deploy
1. Extract this zip.
2. Upload all extracted files and the `.streamlit` folder to GitHub.
3. In Streamlit, deploy with main file path: `app.py`.
4. Reboot / redeploy the app.


## V11 fixes
- Improved hero image layout with a large background hero and readable overlay card.
- Bundled DejaVu fonts inside the project for better Russian PDF rendering.
- Cleaned Russian PDF text and reduced English text in Russian reports.


## V12 hero update
- Keeps the working Russian PDF and language/currency logic from V11.
- Changes only the home hero section to an automatic university photo carousel.
- Adds all carousel images to the package.
