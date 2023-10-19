# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to call the odds api and get past and current game odds from various bookmakers. This data is then saved in the database in the same table as my predictions for displaying.

# Architecture Diagram
<img width="763" alt="OddsGetterDiagram" src="https://github.com/cole-titze/nhl-bookmaker-odds-getter/assets/95884122/6b83ccf7-9f13-47d3-861b-855cc15f49b3">

This is the overall execution architecture of the program. Entry initializes the objects and injects the dependencies to business logic. The business logic layer gets all of the data using the nhl data service. It then translates the responses into objects that get stored into the database using the data repository. The repository also takes the data collected by the business logic and stores it to the database. The entities are the objects shared by the layers.
