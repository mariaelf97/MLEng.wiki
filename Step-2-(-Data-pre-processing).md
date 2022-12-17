One final dataset called "joined_team_batting_pitching_boxscore_diff" was extracted and passed to the python script.
- Handling missing values :
(Mistake) At first, when calculating rolling sum for each feature I used IFNULL(var_name,0) function which changed all null values to 0 but I noticed that I am introducing bias to data this way by adding a static value to each missing cell without any solid rationale. 
Then I decided not to use this function anymore and instead look into how many missing values my data actually had.
When checking for missing values, I noticed that some cells were empty and not recognized as NULLs by python. Using df.mask(df=="") method helped me change these values and calculate the total number of missing values.

Results
2 variables and their derivatives had more than 2000 missing values :
1. pitching_go_to_ao
2. batting_go_to_fo 
These variables were removed from the analysis due to huge number of missing values. The remaining 219 missing values were removed because of the small ratio.

- Changing response variable to numeric
This was done because machine learning algorithms cannot handle categorical variables (winner is the home team is indicated as 1, else 0)
- removing unnecessary variables 
team_id and game_id were further removed from the dataset as they did not provide any additional information to the model.
[ notes ] I am not entirely sure about this but if we want to include these, they should be categorical and change to numeric using one_hot encoding approach. This may not be a good idea as it introduces thousands of new features to the model.
- Removing highly correlated variables
As using highly correlated values increases the risk of model over fitting, I used upper triangular part of the correlation matrix to determine which variables were highly correlated. For this purpose, I used 0.7 as my correlation ratio threshold. The remaining variables were further analyzed to find the best features to include in the model.
- Train test split for RF feature importance analysis
My dataset contained 1944 days, therefore, I decided to split it to train test using 0.2 as test ratio and 0.8 (1555 days) as train ratio.
The cutting threshold would be 2011-06-02.
- RF variable importance analysis listed the following 21 features as the most significant features:

- The aforementioned features were further investigated using mean of response plots, regression analysis, brute force tables.
Average batting for away team was found as one of the most predictive variables using the weighted mean of response value, its predictor response plot also showed lower mean value for the winner team. mean of response plot also showed a pattern in mean value of response in the fifth bin of the predictor.

