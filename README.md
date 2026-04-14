# Stock Market Analysis & Visualization Dashboard
### Comprehensive Analysis of Tech Stocks using Finnhub API

---

## 📊 Project Overview

A complete data analysis and visualization project that fetches real-time stock market data using the **Finnhub API** and performs comprehensive analysis across multiple dimensions:
- **Composite Ranking**: Overall stock performance scoring
- **Value Analysis**: P/E ratios and valuation metrics  
- **Earnings Quality**: Earnings beat rates and surprises
- **Market Sentiment**: News article sentiment analysis

**Featured Companies**: Microsoft (MSFT), Amazon (AMZN), Google (GOOGL), Salesforce (CRM), Oracle (ORCL)

---

## 🎯 Key Features

✅ **Real-time API Integration**
- Fetches company profiles, financial metrics, earnings data, and news articles from Finnhub API
- Processes and cleans data into SQLite database for persistent storage

✅ **Multi-Dimensional Analysis**
- Composite ranking system combining P/E, earnings beats, and sentiment
- Correlation analysis between key financial metrics
- Sentiment analysis using TextBlob NLP library

✅ **Professional Visualizations**
- 11+ publication-ready charts and visualizations
- A4-sized executive dashboard for presentations
- Interactive scatter plots, heatmaps, and performance charts

✅ **Executive Dashboard**
- Single-page summary with key metrics and recommendations
- Color-coded rankings and performance indicators
- PDF and PNG exports ready for stakeholder presentations

---

## 📁 Project Structure

```
stock-analysis/
├── README.md                              # Project documentation
├── requirements.txt                       # Python dependencies
├── Stock_Data_API.ipynb                  # API data fetching script
├── Stock_Data_Analysis.ipynb             # Main analysis notebook
│
├── data/
│   └── competitor_intel.db               # SQLite database with aggregated data
│
├── dashboards/
│   ├── Stock_Investment_Dashboard_A4.pdf # Executive dashboard (PDF)
│   └── Stock_Investment_Dashboard_A4.png # Executive dashboard (PNG)
│
├── outputs/
│   └── [Generated visualizations]
│
└── notebooks/
    └── [Analysis notebooks]
```

---

## 🚀 Quick Start

### 1. **Prerequisites**
- Python 3.9+
- Finnhub API key (free from https://finnhub.io)

### 2. **Installation**
```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/stock-analysis.git
cd stock-analysis

# Install dependencies
pip install -r requirements.txt
```

### 3. **Setup**
```python
# In Stock_Data_API.ipynb, update your API key:
API_KEY = "your_finnhub_api_key_here"
```

### 4. **Run Analysis**
```bash
# Open and run notebooks in Jupyter
jupyter notebook Stock_Data_API.ipynb
jupyter notebook Stock_Data_Analysis.ipynb
```

---

## 📊 Analysis Dimensions

### **1. Composite Ranking** (Overall Score)
- Combines P/E Rank, Earnings Beats Rank, and Sentiment Rank
- **Results**: MSFT (2.33) > CRM (2.67) > ORCL (3.17) > GOOGL (3.33) > AMZN (3.50)

### **2. Value Analysis (P/E Ratio)**
- Identifies undervalued vs overvalued stocks
- **Best Value**: CRM at P/E 20.4 (vs sector avg 26.0)
- **Most Expensive**: AMZN at P/E 32.9

### **3. Earnings Quality**
- Beat rate analysis over last 4 quarters
- **Perfect Scorers (100%)**: MSFT, CRM, GOOGL
- **Overall Sector Beat Rate**: 90%

### **4. Market Sentiment**
- News sentiment analysis (last 30 days, 50 articles per stock)
- **Distribution**: 63% Neutral, 25% Positive, 12% Negative
- **Best Sentiment**: AMZN (0.260) | **Lowest**: CRM (-0.080)

---

## 📈 Key Findings

🏆 **Best Overall**: **MSFT** (Score: 2.33)
- ✅ Perfect earnings record (4/4 beats)
- ✅ Moderate valuation (P/E 23.1)
- ✅ Positive sentiment (0.160)

💎 **Best Value**: **CRM** (P/E 20.4)
- Lowest P/E ratio in segment
- Strong earnings track record (4/4)
- Room for upside on sentiment

📈 **Growth Pick**: **GOOGL** (4/4 beats, strong growth)

---

## 🔧 Technologies Used

| Technology | Purpose |
|-----------|---------|
| **Python 3.9+** | Core language |
| **Pandas** | Data manipulation & analysis |
| **SQLite3** | Data persistence |
| **Finnhub API** | Real-time financial data |
| **TextBlob** | NLP sentiment analysis |
| **Matplotlib/Seaborn** | Data visualization |
| **Jupyter Notebook** | Interactive analysis environment |

---

## 📊 Visualizations Included

| Chart | Purpose |
|-------|---------|
| **Composite Ranking** | Overall performance comparison |
| **Component Breakdown** | P/E, Earnings, Sentiment scores |
| **P/E Ratio Comparison** | Valuation analysis |
| **P/E vs Market Cap** | Size-adjusted valuation |
| **Earnings Beats/Misses** | Consistency analysis |
| **Earnings Surprise Box Plot** | Distribution of surprises |
| **News Sentiment Heatmap** | Sentiment by stock |
| **Correlation Matrix** | Metric relationships |
| **Revenue vs Sentiment** | Growth-sentiment relationship |
| **ORCL Sentiment Breakdown** | Detailed stock analysis |
| **Executive Dashboard** | One-page summary (A4) |

---

## 💡 Investment Recommendations

### 🎯 **Growth Investors**
- **MSFT**: 4/4 earnings beats, positive sentiment
- **GOOGL**: Strong earnings record, growth trajectory

### 💎 **Value Investors**
- **CRM**: Lowest P/E (20.4), strong fundamentals
- **MSFT**: Reasonable P/E (23.1) relative to quality

### ⭐ **Balanced Strategy**
- Top 3: MSFT → CRM → ORCL

---

## 📄 Sector Metrics Summary

| Metric | Value |
|--------|-------|
| Average P/E Ratio | 26.0 |
| Average Sentiment | 0.132 |
| Overall Beat Rate | 90% |
| Avg Market Cap | $1.5T |
| News Distribution | 63% Neutral, 25% Pos, 12% Neg |

---

## 🔐 Data Source & Attribution

- **Financial Data**: Finnhub API (https://finnhub.io)
- **Sentiment Analysis**: TextBlob (built on pattern.en database)
- **Analysis Period**: Last 4 quarters + Last 30 days for sentiment

---

## 📝 Files Description

### **Notebooks**
- `Stock_Data_API.ipynb` - Fetches and aggregates data from Finnhub API
- `Stock_Data_Analysis.ipynb` - Complete analysis with 11+ visualizations

### **Data**
- `competitor_intel.db` - SQLite database containing:
  - `profiles` - Company profile data
  - `financials` - Financial metrics
  - `earnings` - Quarterly earnings data
  - `news` - Sentiment analysis data
  - `master` - Aggregated metrics with rankings

### **Dashboards**
- `Stock_Investment_Dashboard_A4.pdf` - Professional one-page summary
- `Stock_Investment_Dashboard_A4.png` - High-res image version

---

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ API integration and data fetching
- ✅ Data cleaning and transformation
- ✅ Database design and SQL queries
- ✅ Statistical analysis and correlation
- ✅ NLP sentiment analysis
- ✅ Professional data visualization
- ✅ Financial metrics analysis
- ✅ Jupyter notebook best practices

---

## 🚨 Limitations & Disclaimers

⚠️ **Important**: This analysis is for educational purposes only and should NOT be used as financial advice.

- Analysis based on historical data (may not predict future performance)
- Sentiment analysis limited to headlines (not full articles)
- Small sample size (5 stocks, 4 quarters of data)
- Does not account for macroeconomic factors
- API rate limits may affect real-time data freshness

---

## 🤝 Contributing

Suggestions for improvements:
- Add real-time portfolio tracking
- Expand to more stocks/sectors
- Implement machine learning for predictions
- Add interactive Plotly dashboards
- Extend sentiment analysis to full articles
- Add technical analysis indicators

---

## 📧 Contact & Support

For questions or suggestions, please feel free to reach out or open an issue.

---

## 📄 License

This project is open source and available under the MIT License.

---

**Last Updated**: April 2026  
**Project Status**: ✅ Complete & Ready for Production
