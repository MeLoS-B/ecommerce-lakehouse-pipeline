# E-commerce Lakehouse — Finance Data Pipeline

## 1. Project Overview

This project implements a Bronze → Silver → Gold data pipeline for an e-commerce dataset.

The main objective is to transform raw e-commerce data into trusted, business-ready datasets that Finance can use to analyze revenue and payment reconciliation.

The pipeline processes the following datasets:

- Customers
- Products
- Orders
- Order Items
- Payments

The pipeline focuses on data quality, validation, reconciliation, and business reporting.

---

## 2. Medallion Architecture

The pipeline follows the Medallion Architecture:

```text
Raw CSV Files
     ↓
   Bronze
     ↓
Data Quality & Validation
     ↓
   Silver
     ↓
Business Transformations & Reporting
     ↓
    Gold