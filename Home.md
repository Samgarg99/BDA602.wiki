Welcome to the BDA602 wiki!

This is the final machine learning project for the baseball games win prediction!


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

The output of the sql file is loaded into the python and used for our analysis. 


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


