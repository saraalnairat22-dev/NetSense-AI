# NetSense AI — Final Project Submission

This submission contains the original machine-learning project and its accompanying website.

## Folder structure

- `01_Source_Code/` — original project files, notebook, data, trained models, and results.
- `02_Website/` — bilingual (Arabic/English) website for presenting the project and its results.

## Run the website

1. Open the `02_Website` folder in Visual Studio Code.
2. Open a terminal in that folder.
3. Run:

   ```powershell
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser.

Keep the terminal open while using the website. Stop the server with `Ctrl + C`.

## About the website and models

The website is a static presentation and results dashboard. It displays project results and includes a small browser-based demonstration. It does **not** run the trained TensorFlow/Keras models or provide live network monitoring. The trained models and analysis notebook are included separately in `01_Source_Code/`.

## Run the notebook

Open `01_Source_Code/NetSense_AI.ipynb` in Jupyter Notebook or Visual Studio Code. Install dependencies from `01_Source_Code/requirements.txt` in a suitable Python environment before running the notebook.

---
# مشروع NetSense AI — التسليم النهائي

هذا المجلد يجمع ملفات المشروع الأصلية مع الموقع الإلكتروني الخاص بعرض المشروع.

- `01_Source_Code`: الكود الأصلي، ملف Notebook، البيانات، النماذج المدربة والنتائج.
- `02_Website`: الموقع التعريفي ولوحة عرض النتائج باللغتين العربية والإنجليزية.

## تشغيل الموقع

1. افتح مجلد `02_Website` في VS Code.
2. افتح Terminal داخل هذا المجلد.
3. شغّل الأمر:

   ```powershell
   python -m http.server 8000
   ```

4. افتح الرابط `http://localhost:8000` في المتصفح.

اترك نافذة Terminal مفتوحة أثناء استخدام الموقع، ولإيقاف السيرفر اضغط `Ctrl + C`.

## ملاحظة تقنية

الموقع واجهة عرض ثابتة للنتائج ويتضمن تجربة توضيحية بسيطة؛ ولا يشغّل نماذج TensorFlow/Keras مباشرة ولا يراقب الشبكة بشكل حي. النماذج وملف التحليل موجودة في `01_Source_Code/`.
