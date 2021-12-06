# IPTC Sport Model Use Cases

To manage scope, these use cases are restricted to team sports for now. The questions are for data directly available within the samples, not derivative post-processing or analysis.

Use cases are divided among scope (event, season, all-time) and sub-divided by entity (player, team, league).

# All time 

## Player
1. Career stats (Goals, assists, etc.)
1. Biographical details (Height, weight, nationality, place and date of birth, etc.)
1. Which teams did this player play for during their career?

## Team
1. Overall record
1. Championships/Competitions won
1. Which players were on this team at this particular time (including "right now")?
1. Handling teams that move cities and change names - e.g. New Orleans Jazz became Utah Jazz - all players were the same, it was the same legals entity, but the name and home stadium changed

# Season Questions 

## Player
1. Season stats (Goals, assists, etc.)

## Team
1. Who plays for the team? (Includes jersey number, position, etc.)
1. What is the team's record so far? (Games played, wins, losses, ties, clean sheets/shutouts, etc.)
1. What is the team record broken down into home and away events?
1. Scoring for and against in current season?
1. How many penalty shots against and allowed?
1. Infractions committed, broken down by type (yellow/red, fouls, TK, particular for other sports)

## League
1. What are the current standings? (Includes games played, wins, losses, ties, etc.)
1. Who is the scoring leader?
1. Who are the top 20 scorers?
1. What is the full league schedule (including fixtures and results)?
1. What are the teams in a competition or league?
1. Infractions leaders
1. What is the structure of the seasonal competition? (league competition, regular and post-season, groups/knockout, etc.)

# Event Questions 

## Player
1. Was this player in the starting line up?
1. Which players scored goals and when? (requires Actions)
1. How many minutes did this player play?
1. Did this player score a goal?
1. What type of goal? (Penalty, freekick, power-play, three-pointer, field goal, etc.)
1. What method of goal? (Header, left foot, rush, pass, etc.)
1. Did the player assist a goal?
1. Was the player substituted? - Y/N and time they went off (NB: this is same as "1. Who were the subs for each team in this match?" Right?
1. Was this player penalized and what for? (Includes penalty level: straight red, major, minor, etc. Includes time)

## Team
1. What is the starting lineup? (including position slated)
1. Which team won the game?
1. What was the score of the game?
1. Who were the substitutes and positions played? (baseball, soccer, American football)
1. Who got penalized?

## League
1. What are the current scores? (Scoreboard)
1. What is the current status of an event (pre-, mid-, post-, postponed, suspended, canceled, etc.)
1. What was the result the last time these two teams met? Across all competitions this season 
1. Where are today's matches being played?
1. What time does game begin?
1. Who are the referees?
1. What was the attendance for this match?

## Other
1. Show linking from event action to description, article, photo and video.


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
The incident happened just 14 minutes into the Group H tie, which was still goalless. The match recommenced from the 14th minute the following day's kick-off at 17:55 GMT. Opta reused the same match ID (g2170557) over both days with different kick off times, the status moved from mid-event through abandoned then pre-event when rescheduled. 

## Edge Cases
1. Disciplinary action before event started. Real world example - 2017-11-02 Vitória Guimarães v Marseille in Europa League. Evra, starting on the bench for Marseille, received red card ejection before the soccer match started.
1. Score recorded after the event concluded. Real world example - 2020-10-26 Brighton and Hove Albion v Manchester United, English Premier League. Bruno Fernandes scored a penalty that was awarded (by the video assistant referee) after the final whistle.

## eSports (aka "Competitive Gaming")

## Positions

1. Where is player X at time Y?
2. Where is the hockey puck at time Y?

## Objects

1. What horse was jockey X riding?