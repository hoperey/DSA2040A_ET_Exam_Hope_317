# ETL Exam Project - Superstore Sales Data Pipeline

## 1. Project Overview

This project implements a comprehensive ETL (Extract, Transform, Load) pipeline for analyzing superstore sales data. The system processes a realistically sized dataset of 9,800 retail transactions, demonstrating professional data engineering practices from initial data extraction through to business-ready analytical datasets. The pipeline addresses real-world data challenges including encoding issues, missing values, and data quality validation while creating valuable business intelligence features.

The implementation follows industry-standard ETL methodologies with robust error handling, comprehensive data validation, and professional documentation. The final output provides a cleaned, enriched dataset suitable for business reporting, analytical modeling, and decision support systems.

## 2. Data Source

**Dataset:** Superstore Sales Dataset  
**Origin:** Kaggle Retail Analytics Repository  
**Records:** 9,800 transactions across multiple years  
**Dimensions:** 18 columns covering comprehensive retail operations

### Dataset Composition:
- **Order Management:** Order IDs, dates, shipping information and modes
- **Customer Intelligence:** Customer profiles, segmentation, geographic distribution
- **Product Catalog:** Categories, sub-categories, and product details
- **Sales Metrics:** Transaction values, quantities, and regional performance
- **Geographic Data:** Multi-level location information from postal codes to regions

## 3. ET Phases

### Extract Phase

The extraction phase focused on comprehensive data assessment and quality evaluation. The dataset was successfully loaded with proper encoding handling, revealing a high-quality source with minimal data issues. Key achievements included:

- Successful resolution of encoding requirements using Latin-1 standard
- Identification of only 11 missing values concentrated in postal code fields
- Verification of zero duplicate records indicating excellent data integrity
- Creation of a strategic incremental dataset (5,000 recent records) for realistic pipeline testing
- Comprehensive data profiling establishing a solid foundation for transformation

The extract phase confirmed the dataset's readiness for transformation with over 99.9% data completeness and well-maintained structural consistency.

### Transform Phase

The transformation phase enhanced the dataset through systematic data enrichment and business intelligence creation:

**Data Quality Enhancement**
- Complete resolution of missing values through appropriate imputation strategies
- Structural standardization of column names and data types
- Successful datetime conversion enabling temporal analysis capabilities

**Business Intelligence Development**
- Customer segmentation into bronze, silver, and gold tiers based on lifetime value
- Sales categorization using statistical quartiles for balanced distribution
- Comprehensive temporal feature extraction supporting seasonal analysis
- Regional performance metrics and geographic intelligence

**Advanced Analytics Integration**
- Statistical outlier detection using interquartile range methodology
- Customer lifetime value calculations and order pattern analysis
- Product category performance benchmarking
- Data validation frameworks ensuring business rule compliance

The transformation phase successfully converted raw transaction data into a strategic analytical asset, achieving 99.9% data completeness with enhanced business context.

## 4. Tools Used

- **Python 3.x** - Core programming language for data processing
- **Pandas** - Data manipulation, cleaning, and transformation operations
- **NumPy** - Numerical computations and mathematical operations
- **Matplotlib** - Data visualization and analytical reporting
- **Seaborn** - Statistical visualization and enhanced charting
- **Jupyter Notebook** - Interactive development and documentation environment
- **Git** - Version control and project management

## 5. Steps to Run the Project

### Environment Setup
```bash
# Install required dependencies
pip install pandas numpy matplotlib seaborn jupyter
```

### Execution Sequence

1. **Project Initialization**
   ```bash
   git clone <repository-url>
   cd ET_Exam_Kendy_317
   ```

2. **Data Extraction Phase**
   ```bash
   jupyter notebook etl_extract.ipynb
   ```
   - Execute all cells sequentially
   - Review data quality assessment reports
   - Examine initial data visualizations

3. **Data Transformation Phase**
   ```bash
   jupyter notebook etl_transform.ipynb
   ```
   - Run complete transformation pipeline
   - Analyze business intelligence enhancements
   - Review transformation validation reports

4. **Output Verification**
   - Verify generated files in `/data/` and `/transformed/` directories
   - Examine visualizations in `/visualizations/` folder
   - Review data quality and metadata reports

### Project Structure
```
ET_Exam_Kendy_317/
├── data/
│   ├── raw_data.csv              # Original source dataset
│   ├── incremental_data.csv      # Recent records subset
├── transformed/
│   ├── transformed_full.csv      # Enhanced analytical dataset
│   ├── transformed_incremental.csv # Transformed recent data
│   ├── data_quality_report.csv   # Quality metrics documentation
│   ├── column_metadata.csv       # Dataset schema documentation
├── visualizations/
│   ├── extract_*.png            # Data exploration charts
│   ├── transform_*.png          # Transformation results
└── notebooks/
    ├── etl_extract.ipynb        # Extraction pipeline
    ├── etl_transform.ipynb      # Transformation pipeline
```

## 6. Sample Outputs and Results

### Data Quality Metrics
- **Initial Dataset:** 9,800 records, 18 columns
- **Final Output:** 9,789 records, 33+ columns (15+ derived features)
- **Data Completeness:** 99.9% with all missing values resolved
- **Duplicate Records:** Zero duplicates maintained

### Business Intelligence Features
- **Customer Segmentation:** Three-tier classification system (Bronze, Silver, Gold)
- **Sales Analysis:** Four-category classification with normalized scoring
- **Temporal Intelligence:** Complete date-based analytical capabilities
- **Regional Analytics:** Multi-dimensional geographic performance metrics

### Transformation Impact
- Successful handling of all data quality issues identified in extraction
- Creation of 15+ business-relevant derived columns
- Implementation of statistical outlier detection and management
- Development of comprehensive customer and product analytics

### Visual Documentation
The project includes extensive visualizations demonstrating:
- Data quality assessment and improvement metrics
- Business intelligence dashboards
- Customer and product analysis charts
- Temporal trend identification
<img width="343" height="183" alt="image" src="https://github.com/user-attachments/assets/debf38a4-e3ca-4aaf-b4d4-9302852d09e6" />
<img width="261" height="259" alt="image" src="https://github.com/user-attachments/assets/a99db2b6-520f-4d12-bbed-a0056a55280c" />
<img width="240" height="208" alt="image" src="https://github.com/user-attachments/assets/823a49a7-8837-4690-8682-9462669d73af" />
<img width="312" height="291" alt="image" src="https://github.com/user-attachments/assets/35e0f220-94c8-4ecc-8ebf-1c081fcf6d1d" />
<img width="342" height="251" alt="image" src="https://github.com/user-attachments/assets/bdc9989e-ccab-4138-8003-dde0a6e81e8a" />
<img width="357" height="285" alt="image" src="https://github.com/user-attachments/assets/02e97272-4316-4a4b-92de-8e7b5d95bfaf" />
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/f1a05dae-232c-459a-90c3-bcc7c1065959" />

The pipeline produces production-ready data suitable for immediate business analysis, reporting, and advanced analytical modeling, demonstrating professional ETL practices and delivering tangible business value.
