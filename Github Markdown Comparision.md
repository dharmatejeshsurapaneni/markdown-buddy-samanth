# Superstore Sales and Orders Analysis Using R

## 1. Project Overview

This project explores sales and order patterns using a **synthetic superstore dataset** in R. The goal is to understand how sales, discounts, orders, and customer segments relate to one another and to present the results through summary statistics and visualizations.

The project aims to:

- Summarize sales and order activity.
- Explore the relationship between discounts and sales.
- Compare results across customer segments, if that field is available in the dataset.
- Check data quality, including missing values.
- Communicate findings using clear tables and charts.

> **Data note:** This project is intended to use synthetic data only. Dataset fields and analysis results will be confirmed once the script and dataset are finalized.

## 2. Installation

Install **R** to run the analysis. **RStudio** is optional but provides a convenient environment for editing and executing R scripts.

The planned packages can be installed from CRAN:

``` r
install.packages(c("dplyr", "ggplot2"))
```

Load them in R:

``` r
library(dplyr)
library(ggplot2)
```

These are planned dependencies; the final package list should match the tested script.

## 3. Dependencies

- **R:** Runs the data analysis code.
- **dplyr:** Supports data cleaning, grouping, and summarization.
- **ggplot2:** Creates data visualizations.
- **RStudio (optional):** Provides an interface for working with R projects.

## 4. Project Structure

The intended project organization is:

- `README.md`: Project overview and instructions.
- `analysis.R`: R script for data preparation, summaries, and charts (to be created or confirmed).
- `data/`: Synthetic dataset used for the analysis (file name to be confirmed).
- `Script_Documentation.Rmd`: R Markdown explanation of the analysis script (to be created).

Update this list to reflect the actual repository contents before submission.

## 5. Example Usage

The planned workflow is to import the synthetic dataset, inspect its structure, check missing values, summarize sales and orders, and create charts.

The following example illustrates the intended approach. **It is not yet a verified extract from the final script.** It assumes the dataset contains numeric `Sales` and `Discount` columns and a `Segment` column.

``` r
library(dplyr)
library(ggplot2)

# Replace the path with the actual synthetic dataset filename.
orders <- read.csv("data/synthetic_superstore.csv")

head(orders)
colSums(is.na(orders))

# Summarize sales by customer segment.
segment_summary <- orders %>%
  group_by(Segment) %>%
  summarise(
    total_sales = sum(Sales, na.rm = TRUE),
    order_rows = n(),
    average_discount = mean(Discount, na.rm = TRUE),
    .groups = "drop"
  )

print(segment_summary)

# Explore the relationship between discount and sales.
ggplot(orders, aes(x = Discount, y = Sales)) +
  geom_point(alpha = 0.6) +
  labs(
    title = "Discount and Sales",
    x = "Discount",
    y = "Sales"
  )
```

**Before running:** Confirm the file path, column names, and data types. `order_rows` counts records, not necessarily distinct orders; use a unique order ID if the analysis requires distinct order counts.

## 6. Expected Outputs

The analysis is intended to produce:

- A preview of the dataset and a missing-value summary.
- Summary statistics for sales and discounts.
- Sales comparisons by customer segment, if available.
- A scatter plot showing discounts versus sales.

Actual results and interpretations will be added after the R script has been run and checked.

## 7. References

- [GitHub Docs: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [tidyverse/dplyr README](https://github.com/tidyverse/dplyr/blob/main/README.md)

## 8. License

No license has been selected yet. Add a license only after deciding how the project may be reused or shared.
