# IPTC Sport Model Use Cases

To manage scope, this is all specific to one competition (Premier League) for now.

At the moment, this is just basic facts rather than looking at more analysis and percentages.

## Team-specific use cases
1. Who are the players in a given team? (This has several variations, as below)
1. Who are the actual starting XI players ("lineup") for a specific match plus substitutes (subs amounts can vary depending on competition)
1. Who is the "Match squad", the people who were chosen to play in a given match?
1. Overall season Premier League Squad for a team (Note: this can be changed for different competitions)
1. Who won a particular match?
1. What was the result of a particular match?
1. How many games has the team played this season so far?
1. How many games has the team won?
1. How many games has the team lost?
1. How many games has the team drawn?
1. How many goals has the team scored in the current season?
1. Who scored the goals for this team in the current season?
1. Handling corrections: sometimes the data companies make mistakes on who scored and corrections are sent out.
1. Handling "dubious goals panel" making corrections post match
1. How many goals has the team conceded?
1. How many clean sheets has the team kept? (i.e. a game played with no goals being scored against the team)
1. How many penalties has the team conceded?
1. How many yellow cards has the team received?
1. How many red cards has the team received?
1. And who got the red cards?
1. What is the players position in the given match/lineup? Eg Defender, GK etc 

## Competition-specific use cases
1. What are the teams in a competition or league? (treat competition and league as the same for now, they may become different later)
2. Competition/tournament structures in football:
  * Premier League - League competition
  * FA Cup - Knockout comp
  * Champions League - Mini league followed by knockout
  * World Cup - Mini league followed by knockout
  * Bundesliga - League competition
  * Serie A  - League competition
  * MLS - Mini leagues followed by knockout
  * Championship - League followed by knockout (playoffs)
3. Competition/tournament structures in other sports:
  * NFL - Mini leagues followed by knockout
  * NBA - Mini leagues followed by knockout
  * NHL - Mini leagues followed by knockout
  * Premiership Rugby - League followed by knockout (playoffs)
  * 7s rugby - Mini leagues followed by knockout
  * NRL - League followed by knockout (playoffs)
  * 6 Nations - League competition
  * Olympic Hockey - Mini leagues followed by knockout
  * Tennis ATP and WTA - Knockout comp
  * F1 - League comp
  * I am sure there are a few more to apply this to.
4. Table - What is the current standings of a given competition/league?
5. Fixtures - What is the schedule of a given competition/league - upcoming matches? 
6. Results - What are the results of all previous matches played in this competition this season?
7. Match Result: Which team won? Was it a draw? What team lost?
8. What was the result the last time these two teams met? In this competition? 
9. Total amount of goals in the comp
10. Who scored the goals in this competition? e.g. +
S. Oliver (Lewes Town)....12 +
P. Kelly (Toronto FC).....11 +
B. Quinn (Melbourne FC)....9
11. Who scored the most goals in this competition?
12. Total amount of yellow cards
13. Total amount of red cards
14. Handling changes to fixtures and lineups: fixtures can change times and dates due to TV schedules, weather and pandemics.

## Individual Player-level use cases
1. Was this player in the starting line up?
1. Was this player a sub in the starting line up?
1. How many minutes did this player play in a specific match?
1. How many minutes has this player played across the whole season? In this competition (e.g. the premier league)?
1. Did this player score a goal?
1. How was this player's goal scored? (Shot, left foot, right foot, Header, Penalty, freekick)
1. Did the player ‘assist’ a goal?
1. Was the player substituted? - Y/N and time they went off
1. Was this player given a yellow card? what for?
1. Was this player given a red card? What for? was it a straight Red card or 2 x yellow = red?
1. How many matches did they play in? (This season)
1. How many matches did they start? (This season)
1. How many matches were they subs in? (This season)
1. What is the squad (shirt) number? (This season)
1. What is the players position? (Eg Defender, GK etc)
1. Stretch: we could do something about touches, passes etc 

## Individual Match-level use cases
1. What was the result the last time these two teams met? Across all competitions this season 
1. Where is this match being played?
1. What time is the kick off for this match?
1. Who is the referee for this match?
1. What's the starting line ups for each team in this match?
1. Who were the subs for each team in this match?
1. What was the attendance for this match?
1. What was the result for this match? Which team won? Was it a draw? What team lost?
1. Who scored? At what time?
1. How many yellow cards? Who got the card? Which team are they in? Why? What time was it awarded?
1. How many red cards? Who got the card? Which team are they in? Why? What time was it awarded?

## Corrections
1. How does the model cope, if the data supplier makes a mistake and sends through a correction several minutes after the original data was published? +
This happens frequently - either a goalscorer was named incorrectly in football or the wrong person was named as a substitute etc
1. Eg Harry Kane was named as the goalscorer in the 85th minute of a Spurs v West Ham EPL match +
After a VAR review in the 87th minute, a correction is sent through from Opta saying it has been designated an own goal.
1. As a Football Editor, I need the data model to cope with multiple corrections to data sent to us from external suppliers, 
during the course of a match and post match. + 
So I can ensure we are showing the correct information to users
1. Real world example - December 2020
PSG v Istanbul Basaksehir Champions league match was abandoned 14 mins into the match and then rescheduled for the next day: 
https://www.bbc.co.uk/sport/football/55242656
https://www.bbc.co.uk/sport/football/55219529
The incident happened just 14 minutes into the Group H tie, which was still goalless. The match will recommence on Wednesday from the 14th minute. Kick-off will be at 17:55 GMT. From a data POV, I am not sure whether the match ID is the same over both days, with different kick off times etc 
or the initial match was defined as abandoned and a new match ID was issued for the rescheduled match. 
