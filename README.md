# Employee Analytics Data-Warehouse (SQL-only)

A mini **star-schema** project that shows end-to-end data-warehouse steps in **plain SQL**:
1. Staging load
2. Data cleansing
3. Slowly-changing-dimension (SCD-2)
4. Fact table load
5. Business queries (head-count, attrition, YoY growth, salary bands)

## ER Diagram
![ERD](./er_diagram.png)

## Run in 2 minutes
```bash
docker run --name pg -e POSTGRES_PASSWORD=root -p 5432:5432 -d postgres
psql -U postgres -h localhost -c "CREATE DATABASE emp_dwh;"
psql -U postgres -h localhost -d emp_dwh -f sql/01_ddl_schema.sql
# ... run 02-07 similarly, or simply: python python/run.py
