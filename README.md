# E-Commerce Order Monitoring Pipeline

## **Project Overview**

This project implements a **real-world e-commerce data pipeline** that monitors orders from placement to delivery and automatically detects delays. The pipeline extracts, transforms, and loads data (ETL) while providing automated alerting for delayed shipments.

**Key Objectives:**

* Generate synthetic e-commerce data.
* Load and store data in a cloud data warehouse (Snowflake).
* Transform and model data using **dbt**.
* Orchestrate workflows and monitor delays using **Apache Airflow**.
* Send email notifications for delayed orders.

---

## **Technology Stack**

| Component                 | Purpose                                                          |
| ------------------------- | ---------------------------------------------------------------- |
| **Python**                | Generate synthetic CSV data for customers, orders, and shipments |
| **Snowflake**             | Cloud-based data warehouse to store raw and transformed data     |
| **dbt (Data Build Tool)** | Transform and model data within Snowflake                        |
| **Apache Airflow**        | Orchestrate data workflows and automate tasks                    |
| **SMTP (Email)**          | Send alerts for delayed shipments                                |

---

## **Project Structure**

```
e-commerce_order_monitoring/
│
├── dummy_data_creation/
│   ├── generate_customers_orders_shipments.ipynb
│   └── customers.csv, orders.csv, shipments.csv
│
├── dbt_e-commerce/
│   ├── dbt_project.yml
│   ├── profiles.yml
│   └── models/
│       ├── staging/
│       │   ├── stg_customers.sql
│       │   ├── stg_orders.sql
│       │   └── stg_shipments.sql
│       └── marts/
│           └── order_status.sql
│
├── airflow_project/
│   ├── dags/
│   │   └── order_monitoring_dag.py
│   ├── scripts/
│   │   └── check_delayed.py
│   └── airflow.cfg
│
└── README.md
```

---

## **Step 1: Generate Dummy Data**

1. Create a Python environment and Jupyter Notebook in the `dummy_data_creation` folder.
2. Generate CSV files for:

   * **Customers:** Names, emails, customer IDs.
   * **Orders:** Order IDs, customer IDs, product details.
   * **Shipments:** Shipment IDs, order IDs, shipped/delivered timestamps.
3. Export the DataFrames as `customers.csv`, `orders.csv`, and `shipments.csv`.

---

## **Step 2: Set Up Snowflake**

1. Create a **Snowflake account**.
2. Create a database named `e-commerce_db` with schemas:

   * `raw` (store CSV data)
   * `analytics` (transformed data)
3. Create tables in the `raw` schema corresponding to your CSV files.
4. Load CSV data into the raw tables via the Snowflake UI.

---

## **Step 3: Transform Data with dbt**

1. Install dbt for Snowflake:

   ```bash
   pip install dbt-snowflake dbt-core
   ```
2. Configure `profiles.yml` with Snowflake connection credentials.
3. Structure the dbt project:

   * `staging` models: Pull raw data (`SELECT * FROM raw.customers` etc.)
   * `marts` models: Join staging tables to create `order_status` view.
4. Include logic to detect delayed shipments:

   * Calculate delivery time (`delivered_at - shipped_at`)
   * If delivery time > 48 hours → mark as **Delayed**
5. Run dbt:

   ```bash
   dbt run
   ```
6. Verify the transformed data in the `analytics.order_status` view in Snowflake.

---

## **Step 4: Orchestrate with Airflow**

1. Create a Python virtual environment and install Airflow with Snowflake connector.
2. Set `AIRFLOW_HOME` to your project folder (`airflow_project`) and initialize:

   ```bash
   airflow db init
   airflow standalone
   ```
3. Create the Airflow DAG `order_monitoring_dag.py`:

   * **Task 1:** Run dbt transformations (BashOperator)
   * **Task 2:** Check for delayed orders (PythonOperator calling `check_delayed.py`)
4. Configure SMTP in `airflow.cfg` to send email alerts for failed tasks.
5. Trigger the DAG in Airflow UI:

   * The pipeline runs dbt transformations
   * Checks for delayed orders
   * Sends email notifications if delays exist

---

## **Step 5: Delay Check Script**

* `check_delayed.py` connects to Snowflake and queries the `order_status` view.
* Raises an exception if any orders have `final_status = 'Delayed'` to trigger Airflow email alerts.
* Uses secure configuration files to store Snowflake credentials.

---

## **Step 6: Pipeline Execution**

1. Trigger the DAG in Airflow UI.
2. dbt transformations execute first.
3. Delayed orders are checked.
4. Email alerts are sent automatically for any delayed shipments.

---

## **Project or Drive Link**

The complete project folder with all code, dummy CSVs, dbt models, and Airflow DAGs is available at:
**[https://drive.google.com/drive/folders/1hImp37php9LrfMgH4n9gLRnHqhS0OtPA?usp=sharing]**

Folder Structure:

* `dummy_data_creation/` → CSV generation notebooks
* `dbt_e-commerce/` → dbt project and SQL models
* `airflow_project/` → DAGs, scripts, and Airflow configuration

---

## **Conclusion**

This project demonstrates a **fully automated e-commerce order monitoring pipeline**, integrating Python, Snowflake, dbt, and Airflow. It showcases:

* End-to-end ETL workflow
* Data transformation and modeling
* Workflow orchestration
* Automated email alerts for delayed orders