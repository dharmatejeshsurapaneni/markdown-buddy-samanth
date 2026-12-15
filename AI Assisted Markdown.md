# Superstore Sales and Orders Analysis Using R

## Project Overview

This project focuses on analyzing synthetic superstore sales and order data using R. The objective is to explore sales performance, order activity, discount patterns, and differences across customer segments. The analysis is intended to help explain how sales and discounts vary across the dataset.

### Project Objectives

- Analyze overall sales and order activity.
- Compare sales across customer segments.
- Examine relationships between discounts and sales.
- Identify missing values and review data quality.
- Generate summary statistics and visualizations.

## Dataset Description

The project is planned to use a **synthetic superstore dataset**. The final file name, number of records, and column names will be confirmed once the dataset is available and checked in R.

The analysis is expected to use the following fields, subject to verification:

- **Sales:** Monetary value of a sale.
- **Discount:** Discount applied to a sale.
- **Segment:** Customer segment associated with the sale.
- **Order ID:** Identifier used to distinguish orders, if available.

Other fields will be documented after inspecting the dataset. No row counts or analysis results are claimed before verification.

## Installation and Requirements

The project is planned to use the following software and packages:

- **R:** Programming language used for data analysis.
- **RStudio:** Optional development environment.
- **dplyr:** For data manipulation, grouping, and summarization.
- **ggplot2:** For creating visualizations.

The final package requirements will be confirmed after the R script is implemented and tested.

## Project Structure

The planned project will contain:

- **synthetic_superstore.csv:** Input dataset (proposed filename; to be confirmed).
- **analysis.R:** R script for superstore sales and orders analysis.
- **Script_Documentation.Rmd:** R Markdown documentation explaining the script.
- **README.md:** Main project documentation.
- **Reflection.md:** Reflection on the AI-assisted documentation process.
- **AI_Appendix.md:** Record of AI prompts and key responses.

## Example Usage

The analysis.R script is intended to perform the following operations:

- Import the synthetic superstore dataset.
- Examine the structure and first few records.
- Identify missing values.
- Prepare sales and discount fields for analysis.
- Summarize sales by customer segment.
- Count records or distinct orders, depending on the available identifiers.
- Examine relationships between discounts and sales.
- Generate a scatter plot and other relevant visualizations.

The dataset path, field names, and types must be checked before running this example. record_count counts rows, not necessarily unique orders.

## Expected Outputs

The planned analysis will produce:

- A summary of the dataset and its structure.
- Missing-value information.
- Total sales summaries by customer segment.
- Order activity summaries when order identifiers are available.
- A scatter plot showing the relationship between discounts and sales.
- Brief explanations of the findings after the analysis is run.

## References

- [GitHub Docs: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [tidyverse/dplyr README](https://github.com/tidyverse/dplyr/blob/main/README.md)
  
## AI Assistance Disclosure

Microsoft Copilot was used to assist with README organization, Markdown formatting, example-code drafting, and documentation review. The AI prompts focused on generating a professional README from the project summary, adding Installation, Example Code, and License sections, and reviewing Markdown syntax and clarity.
