# Multi-Tool AI Agent for Medical Data

This project is a simple AI-based query system for multiple medical datasets. It can run SQL queries on heart, diabetes, and cancer datasets, and provides dummy responses for general questions.

---

## **Project Structure**

1.	Project_Data (folder containing CSV files)
 1.1. heart.csv
 1.2. diabetes.csv
 1.3. The_Cancer_data_1500_V2.csv
2.	multi_tool_ai_agent.py (main Python script with the agent code)
3.	README.md (instructions and project description)
---

> SQLite databases (`.db`) are automatically created from CSVs when running the code.

---

## **Dependencies**

- Python 3.x  
- pandas  
- sqlite3 (built-in with Python)  

Install required Python packages:

```bash
pip install pandas sqlalchemy
```
---
## How to Run
1.	Clone the repository:
```git clone <your-repo-url>
   cd <repo-folder>
```
2.	Make sure the CSV files are in the data/ folder.
3.	Run the main script:
    ```python multi_tool_ai_agent.py```
4.	The script will:

-	Convert CSV files to SQLite databases.
- Run example queries on heart, diabetes, and cancer datasets.
-	Provide a dummy AI response for general questions.

---
# Example Queries (Text Only)
	•	SELECT * FROM heart WHERE age > 60;
	•	SELECT COUNT(*) AS total_diabetics FROM diabetes;
	•	SELECT AVG(age) AS avg_cancer_age FROM cancer;
	•	What are common symptoms of flu?

## Example Output:
	•	Heart query → returns all patients over age 60.
	•	Diabetes query → returns total number of diabetics.
	•	Cancer query → returns average age of cancer patients.
	•	General question → dummy AI response (simulated).
