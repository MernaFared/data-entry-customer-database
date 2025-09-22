# Customer Database (Sample)
This repository contains a sample **Customer Database** created for practicing data entry and processing tasks.
Files included:
- `customers.csv` : CSV file with 150 synthetic customer records.
- `customers.xlsx` : Excel version (if available on your system).
- `customers.sql` : SQL script (SQLite-compatible) to create the `customers` table and insert records.
- `customers.db` : SQLite database file pre-populated with the data.


## How you can use this project

1. **Open `customers.csv` in Excel or Google Sheets**
   - Inspect data, try **Data Validation** for `email` or `zip` columns.
   - Create a PivotTable (in Excel) summarizing customers per `city`.

2. **Import into SQLite (local)**
   - If you have `sqlite3` installed, you can run the SQL script:
     ```bash
     sqlite3 customers.db < customers.sql
     # or open the DB and run queries:
     sqlite3 customers.db
     sqlite> .tables
     sqlite> SELECT COUNT(*) FROM customers;
     ```

3. **Sample SQL queries**
   ```sql
   -- Count customers by city
   SELECT city, COUNT(*) as num_customers FROM customers GROUP BY city ORDER BY num_customers DESC;

   -- Find customers who joined after 2023-01-01
   SELECT * FROM customers WHERE join_date > '2023-01-01' LIMIT 50;

   -- Search by last name
   SELECT * FROM customers WHERE last_name LIKE 'Smith%';
   ```

4. **Add to GitHub**
   - Create a new repository on GitHub (e.g. `data-entry-customer-database`) and push these files.
   - Or upload the ZIP via the GitHub web UI.

## Next steps (ideas to add to your GitHub profile)
- Create a Jupyter Notebook that demonstrates cleaning the CSV with `pandas` and generates a short report.
- Add screenshots of PivotTables or charts.
- Add a short demo video or GIF showing Excel features you used.

---
Generated on 2025-09-21.
