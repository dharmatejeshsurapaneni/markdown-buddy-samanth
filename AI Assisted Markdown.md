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

Install the planned packages in R:

```r
install.packages(c("dplyr", "ggplot2"))
```

Load them with:

```r
library(dplyr)
library(ggplot2)
```

The final package requirements will be confirmed after the R script is implemented and tested.

## Project Structure

The planned project will contain:

- **synthetic_superstore.csv:** Input dataset (proposed filename; to be confirmed).
- **analysis.R:** R script for superstore sales and orders analysis.
- **Script_Documentation.Rmd:** R Markdown documentation explaining the script.
- **README.md:** Main project documentation.
- **Reflection.md:** Reflection on the AI-assisted documentation process.
- **AI_Appendix.md:** Record of AI prompts and key responses.

These are intended filenames, not a claim that every file has already been created.

## Example Usage

The `analysis.R` script is intended to perform the following operations:

- Import the synthetic superstore dataset.
- Examine the structure and first few records.
- Identify missing values.
- Prepare sales and discount fields for analysis.
- Summarize sales by customer segment.
- Count records or distinct orders, depending on the available identifiers.
- Examine relationships between discounts and sales.
- Generate a scatter plot and other relevant visualizations.

The following **illustrative code** shows the planned workflow. It has not been tested against the final dataset and assumes numeric `Sales` and `Discount` columns and a `Segment` column.

```r
library(dplyr)
library(ggplot2)

orders <- read.csv("synthetic_superstore.csv")
head(orders)
colSums(is.na(orders))

sales_by_segment <- orders %>%
  group_by(Segment) %>%
  summarise(total_sales = sum(Sales, na.rm = TRUE),
            record_count = n(),
            .groups = "drop")
print(sales_by_segment)

ggplot(orders, aes(x = Discount, y = Sales)) +
  geom_point(alpha = 0.6) +
  labs(title = "Sales and Discount Relationship",
       x = "Discount", y = "Sales")
```

The dataset path, field names, and types must be checked before running this example. `record_count` counts rows, not necessarily unique orders.

## Expected Outputs

The planned analysis will produce:

- A summary of the dataset and its structure.
- Missing-value information.
- Total sales summaries by customer segment.
- Order activity summaries when order identifiers are available.
- A scatter plot showing the relationship between discounts and sales.
- Brief explanations of the findings after the analysis is run.

## License

This project is prepared for educational purposes as part of BDA400: Data Science Tools and Techniques. No open-source license has been assigned.

## AI Assistance Disclosure

Microsoft Copilot was used to assist with README organization, Markdown formatting, example-code drafting, and documentation review. The AI prompts focused on generating a professional README from the project summary, adding Installation, Example Code, and License sections, and reviewing Markdown syntax and clarity. The draft was revised to distinguish planned work from verified results, avoid inventing dataset dimensions, and clarify the difference between record counts and distinct order counts. The final R code, dataset details, and GitHub Markdown preview still need to be verified independently. Record the AI model/version and exact prompt history in the assignment appendix as required.
