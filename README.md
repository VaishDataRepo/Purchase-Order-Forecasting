# Purchase Order Forecasting & Inventory Risk Analysis

## Overview

A business analytics project focused on integrating demand
forecasts, inventory levels, purchase orders, and supplier
lead times to evaluate inventory availability, identify
potential stockout risks, and support replenishment decisions.

The project demonstrates how existing statistical and
analytical methods can be applied to operational
decision-making and supply chain management.

## Business Problem

Inventory replenishment decisions require a combined
understanding of expected demand, available inventory,
incoming purchase orders, and supplier lead times.

Evaluating these factors independently may overlook
potential inventory shortages or result in inefficient
purchasing decisions.

This project explores an integrated analytical approach
to identifying inventory risks and prioritizing purchase
order decisions.

## Project Objectives

- Integrate multiple supply chain datasets.
- Analyze demand and supply patterns.
- Evaluate inventory availability against forecasted demand.
- Assess potential stockout risks.
- Identify products requiring replenishment attention.
- Support informed purchase order decisions.

## Dataset Overview

The analysis covers 508 products across five datasets:

| Dataset | Purpose |
|---|---|
| Product Catalog | Product information and categories |
| Demand Forecast | Expected demand over 48 weeks |
| Inventory | Available inventory levels |
| Purchase Orders | Incoming supply |
| Lead Times | Domestic and import replenishment timelines |

## Analytical Workflow

```mermaid
flowchart TD
    A[Product Catalog] --> F[Data Integration]
    B[Demand Forecast] --> F
    C[Inventory Data] --> F
    D[Purchase Orders] --> F
    E[Supplier Lead Times] --> F
    F --> G[Data Preparation]
    G --> H[Exploratory Data Analysis]
    H --> I[Inventory Coverage Analysis]
    I --> J[Stockout Risk Assessment]
    J --> K[Product Prioritization]
    K --> L[Purchase Order Decision Support]
```

## Methodology

### Data Integration and Preparation

- Consolidated multiple datasets at the product level.
- Prepared data for comparative analysis.
- Established relationships between demand, inventory,
  purchase orders, and lead times.

### Exploratory Data Analysis

- Applied descriptive statistical methods.
- Examined demand and supply patterns across product
  categories.
- Conducted correlation analysis.
- Used data visualization to examine relationships
  between key variables.

### Inventory Coverage Analysis

- Evaluated available inventory against forecasted demand.
- Calculated estimated weeks of inventory remaining.
- Compared inventory coverage with replenishment lead times.
- Distinguished domestic and import replenishment requirements.

### Stockout Risk Assessment

Developed a composite risk assessment approach incorporating:

- Replenishment urgency
- Forecasted demand volume
- Forecast uncertainty

The assessment supports the prioritization of products
requiring further purchasing or replenishment attention.

## Technology & Analytical Methods

| Category | Methods |
|---|---|
| Data Preparation | Data Integration, Data Cleaning |
| Statistical Analysis | Descriptive Statistics, Correlation Analysis |
| Exploratory Analysis | Demand and Supply Pattern Analysis |
| Inventory Analytics | Inventory Coverage, Lead Time Analysis |
| Risk Assessment | Composite Stockout Risk Scoring |
| Visualization | Statistical and Business Data Visualization |
| Decision Support | Product Prioritization |

## Business Applications

- Inventory management
- Purchase order planning
- Demand and supply analysis
- Supply chain risk assessment
- Inventory replenishment
- Operational decision support

## Key Learnings

- Integrating multiple data sources for business analysis.
- Translating analytical findings into operational insights.
- Evaluating inventory risks using multiple business factors.
- Understanding the relationship between demand,
  inventory availability, and replenishment lead times.
- Applying existing analytical methods to practical
  business decisions.

## Limitations

The analysis depends on the accuracy and completeness of
demand forecasts, inventory records, and lead time estimates.

The risk assessment is intended to support purchasing
decisions rather than replace managerial judgment.

## Project Status

Project period: June 2025 – December 2025.

This repository currently provides project documentation
and an analytical workflow overview.

Source code and datasets are not currently included.

## Author

**Vaishnavi Prasanna Shetty**

Data Engineer | Analytics & Applied AI | Information Systems

MS in Computer Science, Illinois Institute of Technology

[LinkedIn](https://www.linkedin.com/in/vaishnavi-shetty-csgrad/) |
[GitHub](https://github.com/VaishDataRepo)
