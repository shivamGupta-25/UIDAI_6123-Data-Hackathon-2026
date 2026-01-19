# Chronicles of a Nation in Flux
### *Decoding India's Societal Rhythms via the Aadhaar Lifecycle*

[![Team ID](https://img.shields.io/badge/Team%20ID-UIDAI__6123-blue)](https://github.com)
[![Python](https://img.shields.io/badge/Python-3.8%2B-green)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)

---

## 🚀 Getting Started

> **📌 Main Analysis File**: [`UIDAI_Hackathon.ipynb`](./UIDAI_Hackathon.ipynb)
> 
> This is the primary notebook containing all analysis, visualizations, and insights. Open this file to explore the complete project.

---

## 📁 Project Structure

```
UIDAI Hackathon/
│
├── Dataset/
│   ├── Biometric/                    # ~1.86M records across 4 CSV files
│   ├── Demographic/                  # ~2.07M records across 5 CSV files
│   ├── Enrolment/                    # ~1M records across 3 CSV files
│   └── LGD_Govt_District.csv         # Official district mapping
│
├── Docs/
│   ├── IdeaConcept.md                # Detailed project concept
│   └── Dataset_Initial_inspection.ipynb
│
├── **UIDAI_Hackathon.ipynb**        # 🎯 Main analysis notebook (START HERE)
├── District_Mapping.py               # District name standardization (1,212 lines)
└── README.md
```

---

## 📊 Datasets

### Primary Data Sources

| Dataset | Records | Files | Content |
|---------|---------|-------|---------|
| **Biometric Updates** | ~1,861,108 | 4 CSV | Biometric authentication and update transactions |
| **Demographic Updates** | ~2,071,700 | 5 CSV | Address changes, name corrections, demographic modifications |
| **Enrolment Data** | ~1,006,029 | 3 CSV | New Aadhaar enrolments |

**Key Fields**: Date, State, District, Age Group, Gender, Update Type

### Data Processing

`District_Mapping.py` provides comprehensive standardization:
- Handles spelling variations and historical name changes
- Covers all 36 states and union territories
- Maps inconsistent district names to official LGD standards

---

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- 8GB RAM minimum (16GB recommended)

### Quick Start

```bash
# Clone repository
git clone https://github.com/shivamGupta-25/UIDAI_6123-Data-Hackathon-2026.git
cd UIDAI_6123-Data-Hackathon-2026

# Install dependencies
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy jupyter

# Launch notebook
jupyter notebook UIDAI_Hackathon.ipynb
```

---

## 👥 Team

**Team ID**: UIDAI_6123

| Role | Name | Email |
|------|------|-------|
| **Team Leader** | Shivam Raj Gupta | guptashivam25oct@gmail.com |
| **Member** | Mohit Verma | m.verma0087@gmail.com |
| **Member** | Rishi Raj | rishiraj3636@gmail.com |
| **Member** | Utsav Kumar Thakur | thakurutsav45@gmail.com |

---

## 📧 Contact

**Team Leader**: Shivam Raj Gupta  
📧 guptashivam25oct@gmail.com

---

## ⚖️ Copyright & Usage Notice

**© 2026 Team UIDAI_6123. All Rights Reserved.**

This repository and all its contents (code, analysis, documentation, datasets, and visualizations) were developed exclusively for the **UIDAI Data Hackathon 2026** by Team UIDAI_6123.

### Ownership & Rights
- All code, analysis, methodologies, and intellectual property contained in this repository are the original work of Team UIDAI_6123
- Team Members: Shivam Raj Gupta, Mohit Verma, Rishi Raj, Utsav Kumar Thakur
- No violations of intellectual property rights, plagiarism, or unauthorized use of third-party materials have been made

### Competition Phase Restrictions
> **⚠️ IMPORTANT**: Use, reproduction, distribution, or reference to this repository during the active competition phase of the UIDAI Data Hackathon 2026 by any individual or team other than Team UIDAI_6123 is **strictly prohibited**.
> 
> **Exception**: Only official UIDAI Data Hackathon 2026 organizers and evaluators are permitted to access this repository for evaluation purposes during the competition phase.

### Post-Competition Usage
After the conclusion of the hackathon, this work may be referenced with proper attribution to Team UIDAI_6123.

### Disclaimer
This project uses datasets provided by or for the UIDAI Data Hackathon 2026. All analysis and interpretations are those of Team UIDAI_6123 and do not represent official views of UIDAI or the Government of India.

---