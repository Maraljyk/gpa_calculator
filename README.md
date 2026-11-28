# GPA Calculator

A GPA calculator for Turkish universities (AA–FF, 4.00 scale). Works with AKTS or credits.

**Live:** https://gpa--calculator.streamlit.app/

## Features

- Calculates semester and total GPA
- Handles retaken courses (the old grade is removed)
- Finds which grades you need to reach a target GPA
- Shows best, average and worst case results

Use the same unit (AKTS or credits) for all courses and for your previous total.

## Notes

For the target GPA feature, trying every grade for every course takes too long (7^10 ≈ 282 million combinations for 10 courses). So the app first finds the semester GPA you need, then only tries the 3 grades closest to it (3^10 = 59,049).

## Run locally

```
pip install -r requirements.txt
streamlit run app.py
```

There is also a console version: `python gpa.py`

## Built with

Python, Streamlit, pandas

---

Made by Maral Hemdemova