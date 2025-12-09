# Concrete Strength Projections
## Purpose
 to predict the concrete compressive strength given various amounts of different components.

```
Cement (kg/m^3): The amount of cement in the concrete mixture.

Blast Furnace Slag (kg/m^3): The amount of blast furnace slag in the concrete mixture.

Fly Ash (kg/m^3): The amount of fly ash in the concrete mixture.

Water (kg/m^3): The amount of water in the concrete mixture.

Superplasticizer (kg/m^3): The amount of superplasticizer in the concrete mixture.

Coarse Aggregate (kg/m^3): The amount of coarse aggregate in the concrete mixture.

Fine Aggregate (kg/m^3): The amount of fine aggregate in the concrete mixture.

Age (days): The curing age of the concrete (in days).

Compressive Strength (MPa): The target variable representing the concrete's compressive strength.
```
## Summary
### Handling NaN Values and Object Handling
- I handled NaN values by...
1. imputting with 0, as they were clerical errors
**EX:**
```python
df['Superplasticizer'] = df['Superplasticizer'].fillna(0)
# filling clerical errors with 0
```
- I handled The string Value by...
1. Looking at instances of the string, and replacing them with nothing
```python
df['Age'] = df['Age'].str.replace("'", "")
# there was only one string value within the column, so I used the parameters just to search for that instance, and replacec it with nothing
```
2. Converting vales using astype
```python
df['Age'] = df['Age'].astype(float)
# made sure it was numerical
```
### key visuals
#### 1. A heatmap of Correlations of In-State Tuition
![heatmap of correlation](visuals/Correlations_of_Features_and_Target.png)
**a heatmap which shows the correlations between different numerical columns, this was helpful when it came to selecting features in order to create the model**
#### 2. A Regression Line of Strength and cement (in KG)
![Scatter plot](visuals/Relationship_between_Concrete_Strength_and_Cement.png) 
**a regression plot which shows the relationship between the strength of the concrete and the amount of cement used in the mixture. had a decently strong positive correlation**
#### 3. A Regression Line of Strength and Water (in KG)
![scatter plot 2](visuals/Relationship_between_Concrete_Strength_and_Water.png) 
**a regression plot which shows the relationship between the strength of the concrete and the amount of cement used in the mixture. had a somewhat weak negative correlation**
## Model Performance
### Feature Selection
I chose to use all of them, as that is hat gave me the best score
### Model Selection
**I chose several models...**
1. Linear Regression
2. Decission Tree Regressor
3. Random Forest Regressor
**chose these because i'm used to using them**
### Evaluation Metrics

| Model             | R²       |
|-------------------|----------|
| Linear Regressor |65.607 %|
|Decission Tree Regressor|86.718 %|
|Random Forest Regressor|90.858 %|
### pickling
I chose to pickle the random forest model as it had the best R squared score.
## conclusion
#### my analysis was able to create a model that is effecctive at developing predictions, it could be used to...
1. predict the price of concretes strength
2. be used to estimate the strength of concrete based on different critiriea