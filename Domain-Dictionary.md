# IPTC Sport Model Domain Dictionary

The main concepts in the model and their definitions.

* **ParentCompetition** - an organization or governing body organizing competitions 
* **Competition** - a season or tournament eg. English Premier League 2021-2022, or NFL 2021 
* **CompetitionPhase** - a stage or round in a competition eg. World Cup Semi-Finals, NHL post-season 
* **Event** - a meeting of competitors generating results
* **Action** - something that happens within an event, eg. a pass, goal, substitution, infraction, etc.
* **Participation** - a data-generating presence of a player or other participant in an event
* **Membership** - membership of a team or governing body (by team or athlete)
* **Team** - need to distinguish between overall squad, lineup for a given event, actual team at the game

## Comparing the IOC's Olympic Data Feed (ODF)

[cols="2,2a"]
|===

| Scores: Who's winning, and how did the score change?
| http://cv.iptc.org/newscodes/spfixt/event-score +
 http://cv.iptc.org/newscodes/spfixt/scoreboard +
http://cv.iptc.org/newscodes/spfixt/tournament-scoreboard +
http://cv.iptc.org/newscodes/spfixt/winners

| Schedules: Who's playing who, when, and where?
| http://cv.iptc.org/newscodes/spfixt/schedule +
http://cv.iptc.org/newscodes/spfixt/schedule-daily +
http://cv.iptc.org/newscodes/spfixt/schedule-monthly +
http://cv.iptc.org/newscodes/spfixt/schedule-playoff +
http://cv.iptc.org/newscodes/spfixt/schedule-single-team +
http://cv.iptc.org/newscodes/spfixt/schedule-tournament +
http://cv.iptc.org/newscodes/spfixt/tournament-schedule +
(I am assuming that this would cover a season. PK: I’m not sure how this got in there, needs review.)

| Standings: Who's in first place? Who's closest to qualifying for the championship?
| http://cv.iptc.org/newscodes/spfixt/standings +
 http://cv.iptc.org/newscodes/spfixt/standings-by-division

| Statistics: How do the players and/or teams measure up against one another in various categories?
| http://cv.iptc.org/newscodes/spfixt/individual-bests +
http://cv.iptc.org/newscodes/spfixt/individual-stats +
http://cv.iptc.org/newscodes/spfixt/leader-list +
http://cv.iptc.org/newscodes/spfixt/event-highs-player +
http://cv.iptc.org/newscodes/spfixt/event-score +
There are a few more to review

| News: How do we combine editorial coverage of sports with all these data feeds? +
How do we package metadata- and multimedia-filled articles together with sports data?
| http://cv.iptc.org/newscodes/spfixt/general-news +
May need a way of using match IDs or Comp IDs to be surfaced within a general news article +
Note: Fixtures / Match IDs can change if there is a postponement, rearrangement etc +
Eg If a TV station (sky) wants a match on a Monday night rather than the Saturday. Pandemic has added a lot of issues here. +
Teams, Comps and players stay consistent. +
Most news organisations are looking towards a level of automation with aspects of their sport coverage. +
This will allow the organisations to save costs but still provide a level of detail that will engage the audience.

|===


