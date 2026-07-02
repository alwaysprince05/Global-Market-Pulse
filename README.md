# 🌍 Global Market Pulse

> **Created by [Prince Maurya](https://github.com/alwaysprince05)**

**Global Market Pulse** is a real-time animated dashboard that visualizes the synchronized movement of multiple global asset classes — equities, crypto, commodities, and indices — using Python and matplotlib. It loads historical or live market data, normalizes prices, and animates their evolution to help users visually track market co-movement and divergence.

---

## 📸 Dashboard Preview

![Global Market Pulse Dashboard](./dashboard.png)

---

## 📌 What is this project about?

- 📈 Tracks and visualizes how different asset classes move **together or diverge** over time
- 🌐 Uses **real market data** via `yfinance` (with fallback to mock data)
- 🎨 **Animated neon-themed** matplotlib dashboard with dark background
- 🔢 Focuses on **normalized price movement** for easy cross-asset comparison
- 🧩 Modular, clean, and well-structured Python codebase

---

## 🗂️ Project Structure

```
Global-Market-Pulse/
├── main.py                 # Entry point — launches the animated dashboard
├── data_loader.py          # Fetches historical/live market data
├── feature_engineering.py  # Computes features (returns, volatility, etc.)
├── ml_model.py             # ML model for clustering/pattern detection
├── visualization.py        # Visualization helpers and animation logic
├── utils.py                # Utility/helper functions
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/alwaysprince05/Global-Market-Pulse.git
cd Global-Market-Pulse
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the dashboard
```bash
python main.py
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `Python 3.x` | Core language |
| `matplotlib` | Animated charting & visualization |
| `yfinance` | Live/historical market data |
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `scikit-learn` | ML clustering & feature analysis |

---

## 📚 Relevant References

- [Financial Market — Wikipedia](https://en.wikipedia.org/wiki/Financial_market)
- [Asset Class — Wikipedia](https://en.wikipedia.org/wiki/Asset_class)
- [Correlation and Dependence — Wikipedia](https://en.wikipedia.org/wiki/Correlation_and_dependence)
- [Principal Component Analysis — Wikipedia](https://en.wikipedia.org/wiki/Principal_component_analysis)
- [Volatility (Finance) — Wikipedia](https://en.wikipedia.org/wiki/Volatility_(finance))
- [K-means Clustering — Wikipedia](https://en.wikipedia.org/wiki/K-means_clustering)

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).  
© 2026 Prince Maurya
