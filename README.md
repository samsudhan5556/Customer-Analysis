Generate Synthetic Dataset

This section creates a large artificial dataset of 100,000 customers using NumPy and Pandas.
It includes attributes like age, gender, balance, credit score, and activity status.
The dataset simulates real-world banking customer data for analysis and modeling purposes.

2. Create Churn Logic

A custom function is used to determine whether a customer will churn based on certain conditions.
Factors like low balance, low credit score, low tenure, inactivity, and fewer products increase churn risk.
Customers meeting at least three conditions are marked as churned (1), otherwise not churned (0).

3. Data Cleaning

This step checks for missing values to ensure the dataset is complete and usable.
Categorical variables like gender and activity status are converted into numerical form.
This transformation helps in performing analysis and building machine learning models efficiently.

4. Descriptive Statistics

Basic statistical measures such as mean, standard deviation, and range are calculated.
This provides a quick understanding of the dataset’s distribution and variability.
It helps identify patterns, outliers, and overall data characteristics.

5. Churn Analysis

The total number of churned and non-churned customers is calculated and displayed.
The churn rate is computed as a percentage of total customers.
This gives a high-level view of customer retention and business performance.

6. Group-Based Analysis

Customers are grouped by categories like age, gender, activity status, and number of products.
Cross-tabulation is used to compare churn behavior across different groups.
This helps identify which segments are more likely to churn.

7. Relationship Analysis

A correlation matrix is generated to measure relationships between numerical variables.
It shows how strongly features like balance, credit score, and tenure are related.
This analysis is useful for feature selection and understanding data dependencies.

8. Visualizations

Various charts like bar graphs, pie charts, histograms, and scatter plots are created.
These visualizations make it easier to understand trends and patterns in the data.
A heatmap is also used to visually represent correlations between variables.

9. Save Dataset

The final processed dataset is saved as a CSV file for future use.
This allows the data to be reused for machine learning or further analysis.
Saving ensures reproducibility and easy sharing of the dataset.
<img width="589" height="450" alt="image" src="https://github.com/user-attachments/assets/f55b1373-11f3-4867-8524-1a83f7be6791" />
<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/c65b9236-603d-4961-ba1a-cd6f2871b726" />
<img width="589" height="455" alt="image" src="https://github.com/user-attachments/assets/cdeeb733-16bb-4402-9bc5-4b10f09b53c9" />
<img width="570" height="455" alt="image" src="https://github.com/user-attachments/assets/fc2f1523-f631-46ca-acda-9e189b080cb1" />
<img width="552" height="435" alt="image" src="https://github.com/user-attachments/assets/aeb2b55f-ba54-45df-a1da-ece719b99acc" />
<img width="627" height="535" alt="image" src="https://github.com/user-attachments/assets/4e37c90c-28c5-42d4-ac1c-1de11cd5f73f" />





