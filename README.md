# ESG-to-Financial Decision Intelligence Dashboard

> An interactive Business Intelligence application that connects Environmental, Social and Governance (ESG) disclosures with corporate financial performance to help stakeholders understand sustainability trends, risks, and their potential financial implications.

## Overview

Organisations increasingly face pressure to demonstrate sustainable business practices while maintaining financial performance and operational efficiency. However, ESG information and financial reporting are often presented separately, making it difficult for stakeholders to understand the relationships between sustainability performance, corporate risks, and financial outcomes.

The ESG-to-Financial Decision Intelligence Dashboard addresses this challenge by bringing ESG disclosures, financial indicators, sustainability targets, materiality information, reporting quality, and sustainability risks into one interactive analytical environment.

Developed using Python and Streamlit, the dashboard analyses five South African listed companies:

- AVI Limited
- Tiger Brands
- Astral Foods
- RCL Foods
- Libstar Holdings

The project covers financial years 2021–2025 and uses six structured datasets to support company-level analysis, cross-company comparisons, historical trend analysis, and ESG-to-financial relationship exploration.

The dashboard follows the requirements outlined in the `Proposed_Dashboard.pdf` project brief.

Its primary objective is to transform complex corporate disclosures into accessible, evidence-based insights that can support management analysis, sustainability reporting, and financial decision-making.

## Features

### 1. Executive Overview
- Provides an interactive company and financial-year selector.
- Displays financial and ESG key performance indicators (KPIs).
- Summarises sustainability targets and their progress.
- Highlights significant sustainability risks.
- Includes source-traceability functionality for investigating underlying disclosures.

### 2. Company Comparison
- Compares all five companies across financial, environmental, social, and governance indicators.
- Provides interactive comparative visualisations.
- Allows users to examine differences between companies for a selected financial year.
- Separately identifies companies with undisclosed values instead of incorrectly treating missing information as zero.

### 3. ESG Performance Trends
- Tracks individual ESG indicators across financial years 2021–2025.
- Displays historical performance using line charts.
- Calculates year-on-year percentage changes.
- Calculates overall percentage changes between 2021 and 2025 where valid data is available.
- Overlays disclosed sustainability targets where applicable.
- Preserves missing observations rather than connecting unavailable data points.

### 4. ESG and Financial Performance Analysis
- Investigates relationships between ESG indicators and financial performance.
- Uses scatter plots to visualise relationships between selected indicators.
- Includes Ordinary Least Squares (OLS) trendlines.
- Calculates Pearson correlation coefficients.
- Provides correlation tables across financial indicators.
- Uses only company-year observations where both selected indicators have disclosed values.
- Avoids artificial relationships caused by missing-value imputation.

**Analytical consideration:** Correlation does not establish causation. The visualisations are intended to explore relationships rather than prove that ESG performance directly causes financial outcomes.

### 5. Sustainability Risk Analysis
- Analyses sustainability risk frequency by company.
- Examines the relationship between sustainability risks and their potential business implications.
- Presents the Risk → Operational Effect → Financial Effect pathway.
- Provides access to underlying evidence text and source-page references.
- Supports investigation of how sustainability-related risks may affect business operations and financial performance.

### 6. Sustainability Targets and Progress
- Displays individual sustainability targets.
- Presents baseline, target, and current performance values.
- Uses traffic-light status indicators to communicate target progress.
- Provides summary charts for comparing sustainability target performance.
- Distinguishes between targets that have not been achieved and targets where progress cannot be calculated from disclosed information.

### 7. Reporting Quality and Comparability
- Calculates average Reporting Quality Index (0–8) scores by company.
- Compares reporting quality across the five companies.
- Tracks reporting quality trends over time.
- Provides criterion-level reporting quality breakdowns.
- Includes a detailed indicator-level scoring table.

The Reporting Quality Index is explicitly treated as a disclosure-quality measure rather than an ESG performance score.

### 8. Data Quality and Source Traceability
- Preserves distinctions between reported zero values and missing information.
- Supports transparent interpretation of disclosure limitations.
- Maintains links between analytical findings and their underlying source information.
- Avoids silently replacing unavailable values with zero.
- Supports repeatable analysis when updated CSV exports are introduced.

## Screenshots / Demo

**Live Demo:** https://esd-dashboard.onrender.com/

## Technology Stack

- **Programming Language:** Python
- **Application Framework:** Streamlit
- **Data Processing:** Pandas
- **Data Visualisation:** Plotly
- **Statistical Analysis:** Pearson Correlation and Ordinary Least Squares (OLS) regression
- **Data Sources:** Structured ESG and financial disclosure datasets
- **Data Storage:** CSV-based datasets
- **Version Control:** Git and GitHub
- **Deployment:** Render / Streamlit Community Cloud
- **Development Environment:** Visual Studio Code

## Architecture

The application follows a modular, data-driven analytical workflow in which structured corporate disclosures are processed and transformed into interactive business intelligence outputs.

### Data sources

The dashboard uses six CSV datasets:

| Dataset | Purpose |
|---|---|
| `esg.csv` | Environmental, social, and governance performance indicators. |
| `financial.csv` | Corporate financial performance indicators. |
| `materiality.csv` | Sustainability-related material issues and disclosures. |
| `reporting_quality.csv` | Reporting Quality Index and disclosure assessments. |
| `risks.csv` | Sustainability risks and their operational and financial implications. |
| `targets.csv` | Sustainability commitments, baselines, and reported progress. |

### Data flow

1. **Data Input:** The application loads the six structured CSV datasets.
2. **Data Preparation:** Pandas processes the datasets and prepares information for analytical use.
3. **Data Validation:** Missing-value codes and unavailable observations are handled explicitly.
4. **Analytical Processing:** The application calculates KPIs, percentage changes, reporting quality scores, and statistical relationships.
5. **Risk and Target Assessment:** Sustainability risks and target performance are organised for company-level investigation.
6. **Visualisation:** Streamlit and Plotly present the analytical results through seven interactive dashboard pages.
7. **Evidence Exploration:** Users investigate source information and supporting disclosures.
8. **Decision Support:** Stakeholders use the resulting insights to explore sustainability performance and potential financial implications.

### Project structure

```text
esg_dashboard/
│
├── app.py
├── requirements.txt
├── render.yaml
├── README.md
│
└── data/
    ├── esg.csv
    ├── financial.csv
    ├── materiality.csv
    ├── reporting_quality.csv
    ├── risks.csv
    └── targets.csv
```

## Getting Started

### Prerequisites

Ensure the following software is installed:

- Python 3.10 or later, subject to dependency compatibility.
- pip (Python package manager).
- Git.
- Visual Studio Code or another Python-compatible IDE.
- Internet connection for downloading dependencies and optional cloud deployment.

### Installation

Clone the repository:

```powershell
git clone https://github.com/mongeziii/REPOSITORY-NAME.git
```

Navigate into the project directory:

```powershell
cd esg_dashboard
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate the virtual environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Ensure that all six CSV datasets are available inside the `data/` directory before launching the application.

## Configuration

The dashboard uses CSV files stored locally in the `data/` directory.

No external API keys or authentication credentials are specified in the current application documentation.

### Updating the datasets

To refresh the dashboard with updated company information:

1. Obtain the updated CSV exports.
2. Replace the corresponding files inside the `data/` directory.
3. Preserve the existing filenames and column names.
4. Restart or refresh the application.
5. Verify that the updated information is displayed correctly.

The application uses specific missing-value codes:

| Code | Meaning |
|---|---|
| `0` | Reported zero |
| `ND` | Not disclosed |
| `NA` | Not applicable |
| `NR` | Not reported |
| `NC` | Not comparable |

These distinctions are important because an undisclosed value does not necessarily mean that a company recorded zero performance.

## Usage

After installing the dependencies and ensuring the datasets are available, launch the application:

```bash
streamlit run app.py
```

The dashboard will normally be available at:

```text
http://localhost:8501
```

Open the URL in your browser.

### Navigating the dashboard

1. **Executive Overview:** Select a company and financial year to examine its financial and ESG indicators.
2. **Company Comparison:** Compare the five companies across selected financial and ESG metrics.
3. **ESG Performance Trends:** Select an ESG indicator and company to investigate historical performance.
4. **ESG + Financial Performance:** Explore relationships between selected ESG and financial indicators.
5. **Sustainability Risks:** Investigate sustainability risks and their potential operational and financial effects.
6. **Sustainability Targets & Progress:** Examine sustainability commitments and their reported progress.
7. **Reporting Quality & Comparability:** Evaluate disclosure quality and compare reporting practices across companies.

## Deployment

The project includes a `render.yaml` configuration file for deployment through Render.

### Deploying through Render Blueprint

1. Push the project repository to GitHub or GitLab.
2. Sign in to https://render.com/.
3. Select **New + → Blueprint**.
4. Connect your repository.
5. Allow Render to detect the `render.yaml` configuration.
6. Review the service configuration and deploy.

### Manual deployment

If you are not using a Blueprint, create a new Render Web Service and configure:

| Setting | Value |
|---|---|
| Root Directory | `esg_dashboard` (if inside a larger repository) |
| Runtime | Python 3 |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `streamlit run app.py --server.port=$PORT --server.address=0.0.0.0 --server.headless=true` |

If the dashboard folder is the repository root, leave the Root Directory blank.

### Alternative deployment

The application can also be deployed through Streamlit Community Cloud:

https://streamlit.io/cloud

Connect the GitHub repository and select `app.py` as the application entry point.

Deployment availability and hosting limits depend on the platform's current plans and policies.

## Project Status

**Status: Implemented — seven-page interactive dashboard.**

The documented application functionality includes:

- Executive company-level analysis.
- Comparative ESG and financial visualisations.
- Historical ESG performance analysis.
- ESG-to-financial statistical relationship exploration.
- Sustainability risk assessment.
- Sustainability target tracking.
- Reporting quality and comparability analysis.
- Source traceability.
- Missing-value handling and disclosure distinctions.
- CSV-based data refresh capability.
- Render deployment configuration.

### Current limitation

The `materiality.csv` dataset is loaded into the application but does not yet have its own dedicated dashboard page.

A future update could introduce a materiality analysis page to examine material sustainability issues by company and their relationship with other ESG and financial indicators.

## What I Learned

This project strengthened my practical understanding of how data analytics and business intelligence can be applied to corporate sustainability and financial decision-making.

Key learning areas include:

- **Data Integration:** Working with multiple structured datasets and combining information from different reporting categories.
- **Data Cleaning:** Handling missing values, inconsistent reporting codes, and differences in company disclosures.
- **Business Intelligence:** Designing interactive dashboards that transform complex datasets into meaningful business insights.
- **Financial Analysis:** Exploring financial indicators alongside sustainability performance.
- **Statistical Analysis:** Applying Pearson correlation and OLS regression to investigate relationships between ESG and financial indicators.
- **Data Visualisation:** Using Plotly to communicate trends, comparisons, and analytical findings.
- **ESG Analytics:** Understanding environmental, social, and governance indicators and their relevance to corporate performance.
- **Risk Analysis:** Connecting sustainability-related risks to operational and potential financial implications.
- **Data Quality:** Evaluating reporting completeness, disclosure quality, and comparability.
- **Evidence-Based Reporting:** Maintaining traceability between dashboard findings and original corporate disclosures.
- **Application Deployment:** Preparing a Python-based analytical application for cloud deployment.

The project also strengthened my ability to translate complex analytical findings into understandable information that can support business stakeholders and management decisions.

## Future Improvements

- Introduce a dedicated Materiality Analysis page.
- Develop an integrated ESG-to-financial impact analysis framework.
- Introduce more advanced statistical modelling to investigate relationships across multiple financial years.
- Add sector-specific ESG benchmarking.
- Expand automated data validation and quality checks.
- Introduce automated annual report data extraction.
- Develop additional interactive financial and sustainability KPI visualisations.
- Add downloadable executive reports in PDF and Excel formats.
- Introduce historical forecasting for selected ESG and financial indicators.
- Improve company-level disclosure comparability and reporting assessments.
- Expand the dashboard to include additional JSE-listed companies.

## Author

**Elihle Mongezi Shezi**

Junior Data Analyst | Business Intelligence | Data Analytics | Software Development

GitHub: https://github.com/mongeziii

## Licence

No licence has been selected yet. All rights reserved unless otherwise specified by the author.
