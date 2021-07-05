There have been several attempts to add a comprehensive set of sports classes and properties to schema.org. IPTC was involved in some of these.

https://www.w3.org/wiki/WebSchemas/Sports

## 2012 proposal

See PDF proposed to W3C: https://www.w3.org/wiki/images/8/87/Schema-sports-vocabulary-final_20120301.pdf
Classes:
* Thing > Organization > SportsAssociation
* Thing > Organization > SportsTeam
* Thing > Person > SportsAthlete
* Thing > Person > SportsAthlete/Baseball
* Thing > Person > SportsAthlete/Football
* Thing > Event > SportsEvent > SportsMatch
* Thing > Event > SportsEvent > SportsMatch/Baseball.
* Thing > Event > SportsEvent > SportsPeriod
* Thing > Event > SportsEvent > SportsPeriod/Baseball
* Thing > Event > SportsEvent > SportsPeriod/Football
* Thing > Event > SportsEvent > SportsSeries
* Thing > Intangible > Sports > SportsStat
* Thing > Intangible > Sports > SportsStandings
* Thing > Intangible > Sports > SportsMatchCompetitor

and a series of data type classes: SportsGender (enumeration), 

## 2014 proposal

Dan Brickley took previous work between ESPN and Google and worked from there towards a sports vocabulary proposal.

http://blog.schema.org/2014/02/schemaorg-sports-vocabulary.html
https://www.w3.org/wiki/images/b/b9/2014SportsVocab-v3.pdf
"This latest version of the proposal takes advantage of the recently introduced Role vocabulary as
a means for addressing the temporal aspects of many sporting relationships. For example, in
Major League Baseball, a given athlete may be a member of multiple teams, playing multiple
positions, with each combination being finite and varied in length. Roles enable us to support
describing this type of relationship."

Changes proposed:
* New class "CompetitionEvent" introduced as *parent* of SportsEvent (to support things like beauty contests)
* Thing > Event > CompetitionEvent > SportsEvent
...

## 2014 actual changes

Schema.org 1.92 https://schema.org/docs/releases.html#v1.92 in December 2014 had the following changes:
* Thing > Organization > **https://schema.org/SportsOrganization** > SportsTeam - "representing sports organizations, including sports teams, governing bodies, and sports associations."
* "Added a sport property to indicate the associated sport(s) for a SportsOrganization; also added coach and athlete properties. Added numberedPosition property to OrganizationRole. Added homeTeam and awayTeam properties to SportsEvent, alongside a super-property of those, competitor."

## Questions for Dan Brickley and the schema.org team

If we propose our current ontology to schema.org, some questions that we have:

### Handling of controlled vocabularies

We have a prefix for each of our vocabularies - eg "spsocstat" for https://cv.iptc.org/newscodes/spsocstat - and we use the items in those CVs as properties on our objects such as

    <Team> <https://cv.iptc.org/newscodes/spsocstat/goals-total> "3"
    <Team> <https://cv.iptc.org/newscodes/spsocstat/shots-total> "6"

This gives us a lot of flexibility in terms of sport-specific stats, and it allows us to convert easily between SportsML and Sports RDF, but there are a couple of downsides:
* They slightly break the RDF convention of camelCase for property names - the IDs for all SportsML are all "kebab case" eg "line-formation-position"
* Because there are so many stats properties and because they are maintained separately, we don't want to include them in the ontology which makes them a bit hard for users to use. We have to make the documentation clear. Or is there another way of saying "this class can have properties from this external vocabulary"?



