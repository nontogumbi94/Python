# Step 1 — Run pytest on test_name_function.py
![alt text](image.png)

# Step 2 — Break name_function.py deliberately
**Open name_function.py and change the first line from def get_formatted_name(first, last, middle=''): to def get_formatted_name(first, last, middle):**
![alt text](image-1.png)

# Step 3 — Revert the fix, then run test_survey.py
**Put middle='' back in name_function.py (Ctrl+Z, then save) and confirm the repair:**
![alt text](image-2.png)

# Step 4 — Run pytest with no arguments
![alt text](image-3.png)
**Question: Copy test_name_function.py to a new file called name_tests.py, delete the original test_name_function.py, and run pytest. How many tests run?**
![alt text](image-4.png)
**Question: Write a test for store_response() that checks the order of responses is kept**
![alt text](image-5.png)