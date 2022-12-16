[Baseball database](teaching.mrsharky.com/data/baseball.sql.tar.gz) , is a db that contains more than 35 tables with information about baseball games, players, team and etc. To explore the data, I have created an entity relationship diagram ([ERD](https://lucid.app/lucidchart/28e0d7b8-c6a5-403f-b53c-821a4b658b76/edit?viewport_loc=-132%2C696%2C2325%2C1097%2C0_0&invitationId=inv_5f10eba2-ed67-47a4-9ce2-abf6a3930630))
For the purpose of this project which is to predict if the home team is winning, I have used tables as following : 
1. game (to grab date of each game)
2. team_batting_counts (to grab batting statistics for each team)
3. team_pitching_counts (to grab pitching statistics for each team)
4. boxscore (to grab outcome label won/lost)

All feature extraction processes were done using mysql. (please refer to batting_average.sql in the HW folder for the code)
First, game , team_pitching_counts and team_batting_counts were all indexed to make the join query faster.
game table's local_date column was merged into team_pitching_counts and team_batting_counts using game_id column. The following features were selected for the model:
1. team_batting_counts 
- Single
- Double 
- Triple
- atBat
- Home_Run
- Hit
- Walk
- Ground_Out
- Flyout
- Strikeout
- Hit_by_Pitch

2. team_pitching_counts 
- Single
- Double 
- Triple
- atBat
- Home_Run
- Hit
- Walk
- Ground_Out
- Flyout
- Strikeout


The aforementioned features where further used to build features as following:
(Batting) (all values are rolling sum for the last 100 days)
- Single 
- Double  
- Triple 
- atBat  
- Home_Run 
- Hit 
- Walk 
- Ground_Out 
- Flyout 
- Strikeout
- Hit_by_Pitch 
- atBat / Home_Run 
- Walk / Strikeout 
- Ground_Out / Flyout 
- atBat / Hit 
- Home_Run / Hit 
- Hit + Walk + Hit_by_Pitch 
- Single + Double + Triple + Home_Run
- Home_Run / Single + Double + Triple + Home_Run (** This feature is imaginary and made by me)

(Pitching) (all values are rolling sum for the last 100 days) 
- Single
- Double 
- Triple
- atBat
- Home_Run
- Hit
- Walk
- Ground_Out
- Flyout
- Strikeout
- Ground_Out / Flyout
- Strikeout / Home_Run
- atBat / Home_Run
- atBat / Hit


When joining these two tables with the boxscore table, features were divided to away and home features based on the column home_away
Each feature therefore, had 2 values. These values were marked as _home or _away at the end of each variable name.
In addition to all these variables, differences between _home and _away values were also calculated and marked as _diff at the end of each variable name.