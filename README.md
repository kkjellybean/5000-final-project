# Cloud Computing Cost Optimization

## Project Overview

This project investigates AWS EC2 pricing patterns, hardware characteristics, and cloud infrastructure cost optimization using data science and machine learning techniques.

The analysis covers 1,304 unique EC2 instance types and 4,397 instance-region configurations across four U.S. AWS regions.

## Project Objectives

- Understand hardware characteristics and regional pricing differences.
- Identify infrastructure profiles through unsupervised learning.
- Predict EC2 prices and classify instances using supervised learning.
- Identify cost-effective infrastructure configurations based on workload requirements.
- Provide an interactive EC2 cost recommendation tool.

## Data Source

- [AWS Price List Bulk API](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/using-the-aws-price-list-bulk-api.html)
- [Amazon EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [Amazon EC2 On-Demand Pricing](https://aws.amazon.com/ec2/pricing/on-demand/)

## Project Structure

| Directory | Description |
|---|---|
| `assets/` | Images and bibliographic references |
| `data/` | Raw and processed datasets |
| `report/` | Final project report and visualizations |
| `technical-details/` | Data collection, cleaning, analysis, and modeling notebooks |
| `index.qmd` | Project landing page |
| `about.qmd` | Author information |
| `_quarto.yml` | Website configuration |

## Dependencies

- Python
- Jupyter Notebook
- Quarto
- NumPy
- pandas
- Matplotlib
- Seaborn
- SciPy
- scikit-learn
- Requests

## Running the Project

Clone the repository:

```bash
git clone https://github.com/kkjellybean/5000-final-project.git
cd 5000-final-project
```

Install the main Python dependencies:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn requests jupyter
```

Run the analytical notebooks in workflow order, beginning with data collection and data cleaning.

Render the project website:

```bash
quarto render
```

Preview the website locally:

```bash
quarto preview
```

## Author

Kyunghye Kang

M.S. in Data Science and Analytics  
Georgetown University

## Acknowledgments

This project was developed as part of DSAN 5000 at Georgetown University. The use of AI-assisted tools is documented in the LLM Usage Log.