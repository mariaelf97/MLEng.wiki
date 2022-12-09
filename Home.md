This repository contains codes and instructions used to build a prediction model for baseball database.


Steps of the analysis

1. Extracting and building features using the baseball database.

Baseball database is an extremely large database with over N tables. In order to better understand DB structure, an entity relationship diagram ([ERD](https://lucid.app/lucidchart/28e0d7b8-c6a5-403f-b53c-821a4b658b76/edit?viewport_loc=320%2C967%2C2236%2C1307%2C0_0&invitationId=inv_5f10eba2-ed67-47a4-9ce2-abf6a3930630)) was created.

In order to extract features, team_batting_counts and team_pitching_counts were joined to the game table. This is done because game table includes a variable called local_date that is required for further calculation.
Each feature extracted from these tables is a rolling sum of that variable.


The following features were extracted from team_batting_counts and team_pitching_counts table.



