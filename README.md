#  FLIGHT FARE PREDICTION REPORT

---

## EDA

The target variable (**Price**) was found to be **highly right-skewed with significant outliers**, indicating the presence of premium-priced flights. Numerical analysis showed that **Total_Stops** and **Duration** are the most influential features, with prices generally increasing as the number of stops and travel duration increase.  

Time-based features such as **minutes had negligible impact**, while **hours and journey day showed only minor influence**. Seasonal trends were observed due to data being limited to March–June.  

Categorical analysis highlighted that **Airline plays a major role in pricing**, with premium airlines charging significantly higher fares compared to budget carriers. **Source and Destination also affect prices**, reflecting route-specific demand and distance.  

Multivariate analysis further revealed strong **interaction effects**, particularly between **Airline and Total_Stops**, showing that pricing depends on combinations of features rather than individual variables alone.  

Correlation and VIF analysis identified **moderate multicollinearity** between **Total_Stops and Duration**, which was expected, but both were retained due to their predictive importance.

---

## FEATURE ENGINEERING AND PREPROCESSING

Several transformations were applied to improve model performance:

- Converted datetime features into meaningful components (**day, hour, minutes**)  
- Transformed **Duration** into total minutes  
- Extracted route-based features (**Route_1st_stop, Route_2nd_stop**)  
- Created a new feature **Has_2nd_stop** and **Is_businessclass**  
- Removed low-impact features (e.g., **minutes, Journey_month**)  
- Handled categorical inconsistencies and grouped rare categories  
- Applied **One-Hot Encoding** to convert categorical variables into numerical form  
- Reduced skewness using **log transformation**  
- Handled outliers using **IQR clipping**  
- Performed feature selection using **mutual information** to remove low-impact features  

---

## MODELING AND EVALUATION

Multiple models were trained, including:

- **Linear models:** Linear Regression, Ridge  
- **Tree-based models:** Decision Tree  
- **Ensemble models:** Random Forest, Gradient Boosting, XGBoost  

Evaluation was done using:

- **MAE** (Mean Absolute Error)  
- **RMSE** (Root Mean Squared Error)  
- **R² Score**  

Cross-validation confirmed **model stability and generalization**.

---

## MODEL SELECTION

After hyperparameter tuning using **RandomizedSearchCV**:

- **XGBoost achieved the best performance**  
- Lowest **RMSE and MAE**  
- Highest **R² score**  
- Consistent performance across cross-validation  

Although **Random Forest performed closely**, XGBoost showed **slightly better and more stable results**.

---

## CONCLUSION

Flight prices are primarily driven by:

- **Airline type**  
- **Number of stops**  
- **Journey duration**  

with additional influence from **route and demand patterns**.

The presence of **non-linear relationships and feature interactions** makes **ensemble models more effective than linear models**. The final **XGBoost model provides a robust and reliable solution** for predicting flight prices, capturing complex patterns in the data.
