# 🚀 Data Pipeline — dbt Project

![dbt](https://img.shields.io/badge/dbt-1.x-orange?logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8?logo=snowflake&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Overview

This project is a **dbt (Data Build Tool)** pipeline designed to transform raw data into meaningful, analytics-ready datasets using a structured, layered modeling approach.

It follows a **three-layer architecture**:

| Layer | Purpose | Materialization |
|-------|---------|----------------|
| **Staging** | Clean & standardize raw data | `view` |
| **Marts** | Business-ready tables for analytics | `table` |

---

## 🏗️ Project Structure

```
data_pipelinee/
│
├── models/
│   ├── staging/          # Raw data transformation (views)
│   └── marts/            # Final business models (tables)
│
├── analyses/             # Ad-hoc analysis queries
├── tests/                # Data quality tests
├── seeds/                # Static reference data files
├── macros/               # Reusable SQL logic
├── snapshots/            # Slowly changing dimension tracking
├── dbt_project.yml       # Project configuration
└── packages.yml          # Package dependencies
```

---

## ⚙️ Configuration

| Setting | Value |
|---------|-------|
| **Project Name** | `data_pipelinee` |
| **Warehouse** | Snowflake (`dbt_wh`) |
| **Staging Materialization** | `view` |
| **Marts Materialization** | `table` |

---

## 📦 Packages Used

This project uses the following dbt packages:

| Package | Version |
|---------|---------|
| [`dbt_utils`](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/) | `1.3.3` |

Defined in `packages.yml`:

```yaml
packages:
  - package: dbt-labs/dbt_utils
    version: 1.3.3
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Snowflake account
- dbt installed

### 1️⃣ Install dbt

```bash
pip install dbt-core dbt-snowflake
```

### 2️⃣ Configure Your Profile

Create or update `~/.dbt/profiles.yml`:

```yaml
data_pipelinee:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: <your_account>
      user: <your_username>
      password: <your_password>
      role: ACCOUNTADMIN
      database: <your_database>
      warehouse: dbt_wh
      schema: <your_schema>
      threads: 4
```

### 3️⃣ Install Dependencies

```bash
dbt deps
```

### 4️⃣ Run Models

```bash
dbt run
```

### 5️⃣ Run Tests

```bash
dbt test
```

### 6️⃣ Generate Documentation

```bash
dbt docs generate
dbt docs serve
```

---

## 🔍 Key Features

- ✅ **Modular data transformations** — each model has a single responsibility
- ✅ **Scalable layered architecture** — staging → marts separation
- ✅ **Reusable macros** — shared SQL logic across models
- ✅ **Built-in data quality testing** — catch issues early
- ✅ **Snowflake optimized** — leverages warehouse compute efficiently
- ✅ **dbt_utils integration** — extended utility functions

---

## 🧠 Best Practices

- **Staging models** are always materialized as `views` to avoid redundant storage
- **Mart models** are materialized as `tables` for fast query performance
- Clear and consistent **naming conventions** across all models
- **dbt_utils** for reusable, battle-tested SQL patterns
- All models include **schema tests** (not_null, unique, accepted_values)

---

## 📊 Use Cases

- 📈 Building analytics dashboards (Tableau, Looker, Power BI)
- 🗂️ Creating clean reporting datasets for business teams
- 🏭 Data warehouse transformation pipelines
- 🔄 Slowly changing dimension (SCD) tracking via snapshots

---

## 🛠️ Useful dbt Commands

```bash
# Run specific model
dbt run --select model_name

# Run all staging models
dbt run --select staging.*

# Test specific model
dbt test --select model_name

# Check lineage and compile
dbt compile

# Full refresh (rebuild tables from scratch)
dbt run --full-refresh

# Show model dependencies
dbt ls --select +model_name+
```

---

## 🔮 Future Improvements

- [ ] Add more data quality tests (relationships, accepted_values)
- [ ] Implement **incremental models** for large tables
- [ ] Add full **dbt documentation** (`dbt docs generate`)
- [ ] Improve **data lineage tracking**
- [ ] Set up **dbt Cloud** for scheduled runs
- [ ] Add **CI/CD pipeline** for automated testing on PRs

---

## 📚 Resources

- 📖 [Official dbt Documentation](https://docs.getdbt.com)
- 💬 [dbt Community Slack](https://community.getdbt.com)
- 📦 [dbt Hub — Package Registry](https://hub.getdbt.com)
- ❄️ [Snowflake + dbt Setup Guide](https://docs.getdbt.com/docs/core/connect-data-platform/snowflake-setup)

---

## 👨‍💻 Author

**Arman**

---

*Built with ❤️ using dbt and Snowflake*