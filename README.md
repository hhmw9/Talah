talha 
GUL HOSPITAL - PATIENT MANAGEMENT SYSTEM
==========================================

Ye ek Desktop Application hai jo aapke Windows computer par chalegi.
Data local database (hospital.db file) mein save hota hai - internet ki zaroorat nahi.

--------------------------------------------------
STEP 1: PYTHON INSTALL KAREIN (agar pehle se nahi hai)
--------------------------------------------------
1. https://www.python.org/downloads/ se Python download karein (latest version)
2. Install karte waqt "Add Python to PATH" ka checkbox zaroor tick karein
3. Install complete hone ke baad, Command Prompt (cmd) khol kar likhein:
       python --version
   Agar version number show ho, matlab Python install ho gaya hai.

--------------------------------------------------
STEP 2: SOFTWARE CHALAYEIN
--------------------------------------------------
1. "hospital_management.py" file ko kisi folder mein rakhein
   (e.g. C:\GulHospital\)
2. Us folder mein Command Prompt khol kar likhein:
       python hospital_management.py
3. App khul jayegi.

Pehli baar chalane par ek "hospital.db" file automatically usi folder mein
ban jayegi - ismein tamam patients ka record save hoga.

--------------------------------------------------
FEATURES
--------------------------------------------------
- Naya Patient add karna (ID automatically generate hoti hai)
- Patient record update / edit karna
- Patient record delete karna
- Patient ID, Name, ya Consultant Name se search karna
- Sab patients ki list table mein dekhna

--------------------------------------------------
OPTIONAL: .EXE FILE BANANA (double-click se chale, bina Python ke)
--------------------------------------------------
Agar aap chahte hain ke ye ek normal Windows application (.exe) ki tarah
double-click se chale, to apne Windows computer par ye steps follow karein:

1. Command Prompt mein likhein:
       pip install pyinstaller
2. Phir usi folder mein likhein:
       pyinstaller --onefile --windowed hospital_management.py
3. "dist" naam ke folder mein "hospital_management.exe" file ban jayegi.
4. Ab is .exe file ko kahin bhi copy karke double-click se chala sakte hain.

Note: .exe file ko database file (hospital.db) ke saath hi rakhein, warna
naya database ban jayega.

--------------------------------------------------
DATABASE FIELDS
--------------------------------------------------
- Patient ID       (automatic, unique)
- Name
- Consultant Name  (Doctor ka naam)
- Age
- Gender
- Fees

--------------------------------------------------
NEED CHANGES?
--------------------------------------------------
Agar aap koi field add/remove karwana chahte hain (jaise: Contact Number,
Address, Disease/Diagnosis, Visit Date, Discount, etc.) to Claude se
dobara pooch sakte hain.
