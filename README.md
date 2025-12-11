ASSOCIATION RULE ANALYSIS FOR REFUSED CREDIT TRANSACTIONS

This project focuses on analyzing financial data to uncover behavioral patterns and hidden relationships within rejected credit transactions. By applying association rule mining algorithms such as Apriori and FP-Growth, the project identifies characteristics that frequently occur together among customers whose credit requests were denied, offering clearer insights into factors that may contribute to risk or influence credit approval decisions.

The data preprocessing workflow includes data cleaning, handling missing values, encoding categorical variables, and grouping numerical variables into meaningful intervals. After normalization, the dataset is transformed into a transaction format suitable for association rule mining. The Apriori and FP-Growth algorithms are then used to discover frequent itemsets and generate rules that meet the required thresholds for support, confidence, and lift.

The analysis specifically emphasizes rules where the consequent contains “Refused,” helping reveal the combinations of characteristics most commonly associated with rejected transactions. These insights assist learners in understanding data behavior, identifying meaningful patterns, and interpreting support–confidence–lift metrics in real-world contexts.

The project is implemented in Python using libraries such as Pandas, NumPy, MLxtend, and Jupyter Notebook. All data used in this project is strictly for educational purposes and should not be applied to real financial decision-making. Through this project, learners can understand data preprocessing, build an association rule mining pipeline, and draw meaningful conclusions from financial transaction data.
