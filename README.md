# AI Ethics Assignment: COMPAS Bias Audit

## 📋 Project Overview
Comprehensive analysis of algorithmic bias in the COMPAS recidivism risk assessment tool, including bias detection, mitigation, and ethical implications.

## 🗂️ Repository Structure
ai_se_wk7_ethics_assignment/
├── code/ # Python implementation and requirements
├── reports/ # PDF reports for all assignment parts
├── images/ # Generated visualizations
└── README.md # This file


## 📊 Assignment Components

### Part 1: Theoretical Understanding
- **File**: `reports/part1_theoretical.pdf`
- Covers algorithmic bias, transparency, GDPR, and ethical principles

### Part 2: Case Study Analysis  
- **File**: `reports/part2_case_studies.pdf`
- Analysis of Amazon Hiring Tool and Facial Recognition systems

### Part 3: Practical Audit
- **File**: `reports/part3_audit_report.pdf`
- COMPAS dataset bias analysis using AIF360 toolkit
- Code: `code/compas_bias_audit.py`

### Part 4: Ethical Reflection
- **File**: `reports/part4_reflection.pdf`
- Personal reflection on ethical AI development

### Bonus: Policy Proposal
- **File**: `reports/bonus_policy.pdf`
- Healthcare AI ethical guidelines

## 🚀 Quick Start
```bash
# Clone repository
git clone https://github.com/samoyuga/ai_se_wk7_assignment.git
cd ai_se_wk7_assignment

# Install dependencies
pip install -r code/requirements.txt

# Run the bias audit
python code/compas_bias_audit.ipynb

📈 Key Findings
Original FPR disparity: -0.3482

Debiased FPR disparity: 0.0510

Fairness improvement: -0.3992

Accuracy change: -0.0297

🔧 Technologies Used
Python 3.8+

AIF360 (IBM Fairness Toolkit)

Scikit-learn

Pandas, NumPy, Matplotlib

👨‍💻 Author
Samuel Oyuga

Course: AI for Software Engineering

Institution: PLP Academy

Date: 22/11/2025