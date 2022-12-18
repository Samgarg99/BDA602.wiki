### Welcome to the BDA602 wiki!

### This is the final machine learning project for the baseball games win prediction!


# Objective-

1. The main aim of this project is to predict the outcomes of every single game and to see which predictors are most crucial for our prediction.

2. Second goal is to check the correlation between the predictors.

3. Last but not least, the goal is to create a model with best accuracy possible. 


# About the data- 

The main datasets that I have used are- 
1. game
2. Boxscore
3. team_batting_count
4. team_pitching_count

The data provided is mostly clean and does not need any preprocessing. Only the boxscore table has a column winner_home_or_away which has few missing values and I dropped those rows and converted the 'A' to 0 and 'H' to 1.


# Data Transformation- 

Multiple new tables are created by combining the original datasets by using joins. Data for home team and away team is separated into different columns. New features are created based on the data provided and will talk about it in the feature section.


# Loading the data- 

The output of the sql file is loaded into the python and used for our analysis. It can be either done my establishing a connection with MariaDB or saving the sql result into a csv file and loading it into python. 


# Feature Generation- 

15 new features have been generated which includes 5 batting features, 5 pitching features and 5 starting features. The features are listed below along with the links to wikipedia- 

## Batting features- 

1. Batting average on balls in play (https://en.wikipedia.org/wiki/Batting_average_on_balls_in_play)
2. At bats per home run (https://en.wikipedia.org/wiki/At_bats_per_home_run)
3. Batting average (https://en.wikipedia.org/wiki/Batting_average_(baseball))
4. Walk-to-strikeout ratio (https://en.wikipedia.org/wiki/Walk-to-strikeout_ratio)
5. Home runs per hit (https://en.wikipedia.org/wiki/Home_runs_per_hit)

## Pitching features- 

1. Bases on balls per 9 innings pitched (https://en.wikipedia.org/wiki/Bases_on_balls_per_9_innings_pitched)
2. Total batters faced (https://en.wikipedia.org/wiki/Total_batters_faced)
3. Innings pitched (https://en.wikipedia.org/wiki/Innings_pitched)
4. Hits allowed per 9 innings pitched (https://en.wikipedia.org/wiki/Hits_allowed_per_9_innings_pitched)
5. Defense-Independent Component ERA (https://en.wikipedia.org/wiki/Defense-Independent_Component_ERA)

## Starting pitcher features-

1. Rolling sum of HomeRun
2. Rolling sum of Hit by pitch
3. Rolling sum of Walk
4. Rolling sum of Hit
5. Rolling sum of Strikeout

### All the above features are calculated based on the 100 days rolling averages and are calculated for both, home and away team. So, this makes total of 30 features with 15 original. 



# Random Forest Importance- 

Random forest importance scores the features based on their performance and their ability to predict the outcome. The highest importance feature comes out to be Walk_to_strikeout_ratio. The least important feature is Stating_pitcher_hit_by_pitch. 

<img width="1512" alt="Screen Shot 2022-12-17 at 2 03 41 PM" src="https://user-images.githubusercontent.com/89710372/208267629-87d27c57-6ad0-4a29-92e3-ff6dc6163c9f.png">


# T-scores and P-values

P-value or probability value, is a number used for null-hypothesis significance testing. If the p-value for a variable is less than 0.05, it is statistically significant and probably a worthwhile addition to the regression model.  Changes in the independent variable are associated with changes in the dependent variable at the population level. (Reference- Google)

<img width="1512" alt="Screen Shot 2022-12-17 at 2 07 24 PM" src="https://user-images.githubusercontent.com/89710372/208269163-a15c2b59-69b9-4a71-9bdc-743f1ded429d.png">


The variable with lowest p-value and statistically the most significant one is rolling sum of strikeout for starting home pitcher and the variable with highest p-value is rolling sum of home-runs for starting home pitcher and statistically the least significant.


# Mean of Response- 

The data is divided into bins and mean of each bin is compared to the mean of response for that bin. If the variable has higher mean of response score unweighted/weighted, the variable has a higher significance and the response is more dependent on that variable. But if the score is low, response doesn't respond greatly to that variable. 

Graph below shows a variable with least statistical significance and low interaction between response and variable.

<img width="1512" alt="Screen Shot 2022-12-17 at 5 06 24 PM" src="https://user-images.githubusercontent.com/89710372/208272182-921f9c93-b42a-4530-a0a7-391a897924e1.png">


Graph below shows a variable with high statistical significance and high dependance between response and variable.

<img width="1512" alt="Screen Shot 2022-12-17 at 5 06 28 PM" src="https://user-images.githubusercontent.com/89710372/208272183-83793e30-cd10-4bb9-8f48-b1cecc991e37.png">



# Correlation matrix- 

This plot shows the correlation between the predictors. +1 shows a high positive correlation, 0 score depicts no correlation and -1 shows a negative correlation. Usually the variables with high correlation are dropped out to prevent the multicollinearity issue but since our major aim is to predict the goals, multicollinearity won't be an issue. 
 
<img width="1512" alt="Screen Shot 2022-12-17 at 2 07 42 PM" src="https://user-images.githubusercontent.com/89710372/208268002-b01175fd-1702-460d-87c9-a32ff53730fb.png">


<img width="1512" alt="Screen Shot 2022-12-17 at 2 07 50 PM" src="https://user-images.githubusercontent.com/89710372/208270751-1912c130-9ef1-41c7-a58d-375222ed72ff.png">



# Brute Force

It calculates the difference of mean of response of combination of two variables with respect to the response. 

The following plot shows the brute force variable combination with the highest score. 

<img width="1512" alt="Screen Shot 2022-12-17 at 4 21 11 PM" src="https://user-images.githubusercontent.com/89710372/208271160-033aa71d-ef47-40d4-b185-4eb671188118.png">


The following plot shows the brute force variable combination with the lowest score. 

<img width="1512" alt="Screen Shot 2022-12-17 at 5 06 47 PM" src="https://user-images.githubusercontent.com/89710372/208272221-65e72d82-9dde-46b3-8e4f-82f422f89236.png">


# Model Building- 

## Data Split- 

I have done a 80-20 train-test data split based on the dates. 

## Models Used- 

The main classification models that I used for prediction are - 

1. Random forest classifier
2. Logistic regression
3. Support vector machine


## Feature selection- 

I used the top 10 high scoring features and all the features to calculate the accuracy for both the cases. Using all the features gave higher accuracy. Logistic regression and support vector model gave an accuracy of 0.564. 

<img width="1512" alt="Screen Shot 2022-12-17 at 4 34 21 PM" src="https://user-images.githubusercontent.com/89710372/208271479-67ce29e2-ab55-46f6-8f04-1a3b5c850da3.png">


### can the accuracy be increased further? What if new features and other models are added? Let's try out.....


## Additional Features- 

In addition to the 15 features, I have created 2 features which are solely based on the team performance rather than the batter's or pitcher's individual performance. These features are - 

1. Nth match's win percentage -> Number of wins in first n matches / n matches

2. Log5 -> (Pa -(Pa ⋅ Ph))/(Pa+Ph-(2 ⋅ Pa ⋅ Ph) where Pa is the percentage of games won by away team and Ph is the percentage of games won by home team

Log5 has the lowest p-value and the highest mean of response score. This shows that the response is highly dependent on this variable. 


<img width="1512" alt="Screen Shot 2022-12-17 at 4 51 40 PM" src="https://user-images.githubusercontent.com/89710372/208271869-952d914e-db53-48e5-b3dd-243ca8cd7ec0.png">



### Model Evaluation- 

The highest accuracy is given by the support vector model which is 0.573 and 1% higher than before. 

<img width="1512" alt="Screen Shot 2022-12-17 at 4 56 50 PM" src="https://user-images.githubusercontent.com/89710372/208271952-6cf2fe5e-d02d-4331-8ef4-f84c77acea33.png">


I have used 2 additional models - Naive bases and Decision tree. the accuracy given by them is similar to the other models. 

<img width="728" alt="Screen Shot 2022-12-17 at 4 57 08 PM" src="https://user-images.githubusercontent.com/89710372/208271971-053d9e7c-9606-46e7-8661-8d134fbdb14a.png">


# Conclusion- 

Accuracy of prediction depends majorly on the features rather than the model. Most of the models used in this project have similar accuracy and creating an additional features improved the accuracy. 