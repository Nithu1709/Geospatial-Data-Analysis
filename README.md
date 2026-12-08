# Geographic Product Demand Dataset

## Dataset Description

This dataset contains ten million synthetically generated sales transactions from various geographic locations across the globe. It includes details on product sales, revenue, geographic coordinates, and other relevant features that can be used for analyzing geographic influences on product demand.

### File Information:

- **File Name:** `geographic_product_demand_dataset_10M.csv`
- **Number of Records:** 10,000,000
- **Size:** Approximately 903 MB
- **Columns:** 11

### Columns Description:

1. **Location ID**: A unique identifier for each location.
2. **City**: The city where the sales occurred.
3. **State**: The state where the sales occurred, if applicable.
4. **Country**: The country where the sales occurred.
5. **Latitude**: Latitude coordinates for the sales location.
6. **Longitude**: Longitude coordinates for the sales location.
7. **Product ID**: A unique identifier for each product.
8. **Product Category**: The category of the product (e.g., Tablet, Washing Machine).
9. **Sales Volume**: The number of units sold in the transaction.
10. **Sales Revenue**: The revenue generated from the sale.
11. **Date**: The date of the sales transaction (in YYYY-MM-DD format).

## Usage

This dataset is designed for geospatial analysis of product demand, sales forecasting, and machine learning tasks. You can explore geographic patterns in consumer demand and analyze how product categories and sales revenues vary across different regions.

### Example Use Cases:

- **Sales Analysis**: Explore how different regions vary in terms of demand for luxury goods versus essential goods.
- **Geospatial Analysis**: Visualize the geographic distribution of sales volumes and revenues.
- **Time Series Analysis**: Investigate how product demand changes over time and across different regions.
- **Machine Learning**: Build models to predict sales revenue based on geographic and product-related factors.

### Data Preprocessing Tips:

- Convert the `Date` column to a datetime format before conducting temporal analysis.
- Use one-hot encoding for categorical variables like `Product Category` if applying machine learning models.
- Utilize latitude and longitude coordinates for geospatial visualizations.

## License

This dataset is synthetic and does not contain any real-world data. It is free to use for research and educational purposes.

## Acknowledgements

This dataset was synthetically generated to facilitate research in geographic influences on product demand. If you use this dataset in your work, please cite this project accordingly.
