# Power BI Dashboards Portfolio

This repository contains three comprehensive Power BI dashboards designed for different business intelligence use cases: Cybersecurity Analytics, E-Commerce Supply Chain Management, and Uber Operations Analysis.

---

## 📊 Dashboard Overview

### 1. Cybersecurity Dashboard

**File:** `CyberSecurity-Dashboard.pbix`

A comprehensive security analytics platform providing real-time insights into organizational cybersecurity posture, threat intelligence, and incident management.

#### Key Features:
- **Executive Cybersecurity Summary** - High-level security metrics and KPIs
- **Threat Intelligence Dashboard** - Real-time threat monitoring and analysis
- **Security Operations Center** - Operational security metrics and incident tracking
- **Department Risk & Business Impact** - Risk assessment across organizational units
- **Executive Overview** - Strategic security insights for leadership

#### Dashboard Views:

**Executive Cybersecurity Summary**
![Executive Cybersecurity Summary](Pics/cyber/Executive%20Cybersecurity%20summary.png)

**Threat Intelligence Dashboard**
![Threat Intelligence Dashboard](Pics/cyber/Threat%20Intelligence%20Dashboard.png)

**Security Operations Center**
![Security Operations Center](Pics/cyber/Security%20Operations%20Center.png)

**Department Risk & Business Impact**
![Department Risk & Business Impact](Pics/cyber/Department%20Risk%20&%20Business%20Impact.png)

**Executive Overview**
![Executive Overview](Pics/cyber/Executive%20Overview.png)

#### Data Sources:
- `DB/cyber/dim_attack_source.csv` - Attack source dimensions
- `DB/cyber/dim_attack_type.csv` - Attack type classifications
- `DB/cyber/dim_date.csv` - Date dimension table
- `DB/cyber/dim_department.csv` - Department information
- `DB/cyber/dim_security_domain.csv` - Security domain classifications
- `DB/cyber/dim_severity.csv` - Severity level definitions
- `DB/cyber/fact_firewall_uptime.csv` - Firewall uptime metrics
- `DB/cyber/fact_incidents.csv` - Security incident records
- `DB/cyber/fact_patch_compliance.csv` - Patch compliance data
- `DB/cyber/fact_security_posture.csv` - Security posture metrics

---

### 2. E-Commerce Supply Chain Dashboard

**File:** `E-Commerence.pbix`

A comprehensive supply chain analytics solution providing insights into logistics, delivery performance, supplier management, and global operations.

#### Key Features:
- **Executive Supply Chain Summary** - Key supply chain metrics and performance indicators
- **Global Supply Chain** - Worldwide supply chain visibility and analysis
- **Logistics & Delivery Performance** - Shipping and delivery metrics
- **Product & Supplier Performance** - Vendor and product performance analysis

#### Dashboard Views:

**Executive Supply Chain Summary**
![Executive Supply Chain Summary](Pics/ecommerce/Executive%20Supply%20Chain%20Summary.png)

**Global Supply Chain**
![Global Supply Chain](Pics/ecommerce/Global%20Supply%20chain.png)

**Logistics & Delivery Performance**
![Logistics & Delivery Performance](Pics/ecommerce/Logistics%20&%20Delivery%20Performance.png)

**Product & Supplier Performance**
![Product & Supplier Performance](Pics/ecommerce/Product%20&%20Supplier%20Performance.png)

#### Data Sources:
- `DB/Ecommerce/dim_customer.csv` - Customer dimension data
- `DB/Ecommerce/dim_date.csv` - Date dimension table
- `DB/Ecommerce/dim_product.csv` - Product catalog information
- `DB/Ecommerce/dim_region.csv` - Regional information
- `DB/Ecommerce/dim_supplier.csv` - Supplier details
- `DB/Ecommerce/dim_warehouse.csv` - Warehouse locations and details
- `DB/Ecommerce/fact_orders.csv` - Order transaction data

---

### 3. Uber Operations Dashboard

**File:** `Uber-dashboard.pbix`

An operations analytics dashboard for ride-sharing services, providing insights into trip performance, driver metrics, and business operations.

#### Key Features:
- Real-time trip analytics
- Distance and arrival time analysis
- Driver and vehicle performance metrics
- Operational efficiency tracking

#### Dashboard View:

**Uber Operations Dashboard**
![Uber Dashboard](Pics/uber/Dashboard.png)

#### Data Sources:
- `DB/uber/Dataset/uber.xlsx` - Uber trip and operational data

#### Additional Resources:
- `DB/uber/Uber Problems and Bussiness Requirements.docx` - Business requirements documentation

---

## 🚀 Getting Started

### Prerequisites
- **Microsoft Power BI Desktop** (latest version recommended)
- Sufficient permissions to access the data files in the `DB` folder

### Opening the Dashboards

1. **Clone or download this repository** to your local machine
2. **Open Power BI Desktop**
3. **Select the dashboard file** you want to explore:
   - `CyberSecurity-Dashboard.pbix`
   - `E-Commerence.pbix`
   - `Uber-dashboard.pbix`
4. **Refresh the data connections** if prompted to update with latest data

### Data Refresh

All dashboards use CSV/Excel files located in the `DB` folder. To refresh data:
1. Open the dashboard in Power BI Desktop
2. Click **Home** → **Refresh**
3. The dashboard will reload data from the CSV/Excel sources

---

## 📁 Repository Structure

```
.
├── CyberSecurity-Dashboard.pbix    # Cybersecurity analytics dashboard
├── E-Commerence.pbix               # E-commerce supply chain dashboard
├── Uber-dashboard.pbix             # Uber operations dashboard
├── DB/                             # Data sources folder
│   ├── cyber/                      # Cybersecurity data files
│   ├── Ecommerce/                  # E-commerce data files
│   └── uber/                       # Uber operations data files
├── Pics/                           # Dashboard screenshots
│   ├── cyber/                      # Cybersecurity dashboard images
│   ├── ecommerce/                  # E-commerce dashboard images
│   └── uber/                       # Uber dashboard images
└── README.md                       # This file
```

---

## 🎯 Use Cases

### Cybersecurity Dashboard
- **Security Teams**: Monitor threats, incidents, and security posture in real-time
- **IT Leadership**: Track security metrics and compliance
- **Risk Management**: Assess departmental risks and business impact
- **Executives**: High-level security overview for strategic decision-making

### E-Commerce Supply Chain Dashboard
- **Supply Chain Managers**: Monitor end-to-end supply chain performance
- **Logistics Teams**: Track delivery performance and identify bottlenecks
- **Procurement**: Evaluate supplier and product performance
- **Executives**: Strategic supply chain insights and KPIs

### Uber Operations Dashboard
- **Operations Managers**: Monitor trip performance and efficiency
- **Fleet Managers**: Track vehicle and driver metrics
- **Business Analysts**: Analyze operational trends and patterns
- **Executives**: Business performance overview

---

## 🛠️ Technical Details

### Data Model
Each dashboard implements a **star schema** design with:
- **Dimension tables** (dim_*): Reference data and attributes
- **Fact tables** (fact_*): Transactional and metric data

### Key Technologies
- **Power BI Desktop**: Dashboard development and visualization
- **DAX (Data Analysis Expressions)**: Calculations and measures
- **Power Query**: Data transformation and preparation
- **CSV/Excel**: Data source formats

---

## 📧 Contact & Support

For questions, issues, or suggestions regarding these dashboards, please open an issue in this repository.

---

## 📄 License

This project is provided as-is for educational and analytical purposes.

---

**Last Updated:** June 2026
