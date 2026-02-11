# Road Accident Data Analysis 2020 - India

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Latest-green.svg)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive data analysis project examining road accident patterns across 50 million-plus cities in India for the year 2020. This project employs exploratory data analysis (EDA), statistical methods, and data visualization to identify critical factors contributing to road accidents and provide actionable insights for improving road safety.

## 📊 Project Overview

This analysis investigates **989,333 road accidents** recorded across India's 50 largest cities in 2020, resulting in:
- **81,252 deaths** (avg. 223 deaths/day)
- **252,575 injuries**
- Multiple contributing factors analyzed across geographic, behavioral, and environmental dimensions

### Key Findings

🏙️ **Geographic Insights:**
- **Chennai**: Highest accident count (78,459)
- **Delhi**: Most fatalities (7,176)
- **Jabalpur**: Unexpectedly high accidents for city size (57,715)

🏍️ **Vehicle Analysis:**
- **Two-wheelers**: Most vulnerable category (54,356 accidents - 44% of vehicle-specific records)
- **Pedestrians**: 22,189 accidents highlighting infrastructure inadequacy

⚠️ **Traffic Violations:**
- **Over-speeding**: Dominant violation (123,013 accidents - 71% of traffic violations)
- Drunk driving, wrong-side driving, red light jumping also significant

🌤️ **Surprising Pattern:**
- **73% of accidents occur in sunny/clear weather** (126,904), not adverse conditions
- Challenges common assumptions about weather-related risks

🛣️ **Infrastructure:**
- **Straight roads**: 104,223 accidents (6x more than curved roads)
- **Junction-related**: 173,308 total accidents across various junction types

## 📁 Project Structure

```
07_Road_Accident_Data_2020_India/
├── Charts/                          # All visualization outputs (14 charts)
│   ├── Dashboard.png
│   ├── Heatmap.png
│   ├── Top 15 Cities with Highest Road Accidents in 2020.png
│   └── ... (11 more visualizations)
├── codes/
│   └── Road_Accident_data.ipynb     # Main analysis notebook
├── data/
│   ├── roadaccident.csv             # Primary dataset (9,550 records)
│   └── accident_summary.csv         # Processed summary data
├── docs/
│   ├── Regulatory Affairs of Road Accident Data 2020 India _ ML _ FA _ DA projects.pdf
│   └── road_accident_report.pdf     # Comprehensive analysis report
├── README.md
├── requirements.txt
└── .gitignore
```

## 🔧 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Jupyter Notebook or Google Colab

### Installation Steps

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/road-accident-analysis-india.git
cd road-accident-analysis-india
```

2. **Create a virtual environment (recommended):**
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Install required packages:**
```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Running the Analysis

**Option 1: Jupyter Notebook (Local)**
```bash
jupyter notebook codes/Road_Accident_data.ipynb
```

**Option 2: Google Colab**
1. Upload `Road_Accident_data.ipynb` to Google Colab
2. Mount Google Drive and upload the dataset
3. Update file paths in the notebook
4. Run all cells

### Analysis Workflow

The notebook follows this structure:

1. **Data Loading & Preparation**
   - Import libraries
   - Load dataset from CSV
   - Initial data inspection

2. **Data Cleaning**
   - Handle missing values (3 records, 0.03%)
   - Verify data integrity
   - Check for duplicates

3. **Exploratory Data Analysis (EDA)**
   - City-wise accident distribution
   - Cause category analysis
   - Outcome severity assessment
   - Vehicle type involvement
   - Traffic violation patterns
   - Weather condition impacts
   - Junction type analysis

4. **Visualization**
   - 14 comprehensive visualizations
   - Interactive dashboard
   - Heatmaps and comparative charts

5. **Statistical Analysis**
   - Descriptive statistics
   - Cross-tabulation analysis
   - Correlation studies

## 📈 Visualizations

The project generates 14 professional visualizations including:

- **Bar Charts**: City rankings, cause categories, vehicle types, violations
- **Pie Charts**: Outcome distribution proportions
- **Heatmaps**: Cause vs. outcome relationships
- **Dashboard**: 6-panel comprehensive overview
- **Comparative Charts**: Injuries vs. deaths across cities

All charts are saved in the `Charts/` directory with high resolution for presentations.

## 📊 Dataset Information

**Source:** Government of India Open Data Portal (data.gov.in)

**Specifications:**
- **Records:** 9,550 entries
- **Time Period:** Year 2020
- **Geographic Coverage:** 50 million-plus cities across India
- **Columns:** 5 main attributes

**Dataset Structure:**
| Column | Description |
|--------|-------------|
| Million Plus Cities | Names of 50 major Indian cities |
| Cause Category | 6 primary categories (Traffic Control, Junction, Road Features, etc.) |
| Cause Subcategory | 35 detailed classifications |
| Outcome of Incident | 5 types (Deaths, Injuries, Total Accidents, etc.) |
| Count | Numerical frequency of incidents |

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib**: Static visualizations
- **Seaborn**: Statistical data visualization
- **Jupyter Notebook**: Interactive development environment
- **Google Colab**: Cloud-based notebook execution

## 💡 Key Recommendations

Based on the analysis, the following interventions are recommended:

### 1. **Speed Management Framework**
   - Automated enforcement systems
   - Progressive penalty structures
   - Mandatory speed limiters on commercial vehicles

### 2. **Two-Wheeler Safety Mandate**
   - Compulsory ISI-certified helmets
   - High-visibility reflective gear requirements
   - Advanced braking system (ABS) requirements

### 3. **High-Risk City Programs**
   - Dedicated task forces for Chennai and Delhi
   - Accident blackspot identification
   - Enhanced emergency medical response

### 4. **Junction Safety Improvements**
   - Convert high-accident junctions to roundabouts
   - Intelligent traffic signal systems
   - Pedestrian priority phases

### 5. **Data Quality Enhancement**
   - Standardized reporting protocols
   - Digital accident reporting systems
   - Expanded classification categories

## 📚 Documentation

Comprehensive documentation is available in the `docs/` folder:

- **road_accident_report.pdf**: 48-page detailed analysis report covering:
  - Abstract & Introduction
  - Methodology & Data Preparation
  - Exploratory Data Analysis
  - Detailed Findings & Insights
  - Comparative Analysis
  - Visualizations
  - Recommendations (Policy, Infrastructure, Awareness)
  - Limitations & Future Scope
  - Conclusions

## 🔍 Limitations

- **Temporal Scope**: Limited to year 2020 (COVID-19 impact year)
- **High "Others" Category**: 29% of causes unspecified
- **Missing Demographics**: No age, gender, or socioeconomic data
- **No Time-of-Day Data**: Cannot analyze peak hour patterns
- **Reporting Bias**: Potential underreporting of minor accidents

## 🚧 Future Scope

- **Multi-Year Trend Analysis**: Expand to 2018-2025 timeframe
- **GIS Spatial Analysis**: Hotspot mapping and corridor analysis
- **Machine Learning**: Predictive models for accident risk
- **Time-of-Day Analysis**: Peak hour and seasonal patterns
- **International Benchmarking**: Compare with global best practices
- **Real-Time Analytics**: Dashboard for live monitoring

## 👨‍💻 Author

**Mustafiz Ahmed**  
UMID: 05072548678  
Project Duration: July 2025 - January 2026  
Organization: Unified Mentor Private Limited

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Data Source**: Government of India Open Data Portal (data.gov.in)
- **Organization**: Unified Mentor Private Limited
- **Tools**: Google Colab, Python Data Science Stack

## 📞 Contact & Contributions

Contributions, issues, and feature requests are welcome!

Feel free to check the [issues page](../../issues) if you want to contribute.

For questions or collaboration opportunities, please open an issue or submit a pull request.

---

**⭐ If you find this project useful, please consider giving it a star!**

**📊 Data-Driven Insights for Safer Roads**

---

*Last Updated: February 2026*