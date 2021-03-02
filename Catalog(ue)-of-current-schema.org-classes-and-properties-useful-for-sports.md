An extract of all sports-related classes currently in schema.org (as of 11.0, released in Feb 2020)

Generic parent classes are included where they are needed to show the hierarchy of sports classes.

* [Thing](https://www.schema.org/Thing)
  * [Action](https://www.schema.org/Action) - "An action performed by a direct agent and indirect participants upon a direct object." Properties include agent, instrument, location, object ("The object upon which the action is carried out"), participant ("Other co-agents that participated in the action indirectly"), startTime, endTime, actionStatus.
    * [AchieveAction](https://www.schema.org/AchieveAction) - "The act of accomplishing something via previous efforts. It is an instantaneous action rather than an ongoing process."
      * [WinAction](https://www.schema.org/WinAction) - "The act of achieving victory in a competitive activity." Only property is "loser" (the winner is "agent" property, inherited from Action)
      * [LoseAction](https://www.schema.org/LoseAction) - "The act of being defeated in a competitive activity." Property is "winner"
      * [TieAction](https://www.schema.org/TieAction) - "The act of reaching a draw in a competitive activity." No properties defined.
    * [ControlAction](https://www.schema.org/ControlAction) - "An agent controls a device or application." Not quite the same as suspending a football match...?
      * [ResumeAction](https://www.schema.org/ResumeAction) - "The act of resuming a device or application which was formerly paused (e.g. resume music playback or resume a timer)."
      * [SuspendAction](https://www.schema.org/SuspendAction) - "The act of momentarily pausing a device or application (e.g. pause music playback or pause a timer)."
    * [PlayAction](https://www.schema.org/PlayAction) - "The act of playing/exercising/training/performing for enjoyment, leisure, recreation, Competition or exercise." Properties audience and event. Relevant or not?
    * [TradeAction](https://www.schema.org/TradeAction) - "The act of participating in an exchange of goods and services for monetary compensation. An agent trades an object, product or service with a participant in exchange for a one time or periodic payment." Properties are price, priceCurrency and priceSpecification (could be used for player swaps / transfers?? BuyAction and SellAction are children)
  * [CreativeWork](https://www.schema.org/CreativeWork)
    * [Article](https://www.schema.org/Article)
      * [NewsArticle](https://www.schema.org/NewsArticle) (with children, but none relevant to us)
      * [Report](https://www.schema.org/Report)
    * [MediaObject](https://www.schema.org/MediaObject)
      * [ImageObject](https://www.schema.org/ImageObject) (for logos, headshots etc?)
      * [VideoObject](https://www.schema.org/VideoObject) (there's also Clip which might be useful for short videos eg of goals??)
  * [Event](https://www.schema.org/Event)
    * [EventSeries](https://www.schema.org/EventSeries)
    * [SportsEvent](https://www.schema.org/SportsEvent) (no children, as yet)
  * [Intangible](https://www.schema.org/Intangible)
    * [Audience](https://www.schema.org/Audience) (??)
    * [DefinedTerm](https://www.schema.org/DefinedTerm)
      * [CategoryCode](https://www.schema.org/CategoryCode) (??)
    * [Enumeration](https://www.schema.org/Enumeration)
      * Lots of child terms... 
      * [EventAttendanceModeEnumeration](https://www.schema.org/EventAttendanceModeEnumeration) (offline vs online)
      * [StatusEnumeration](https://www.schema.org/StatusEnumeration)
        * [EventStatusType](https://www.schema.org/EventStatusType) (cancelled, postponed, rescheduled, etc)
    * [Quantity](https://www.schema.org/Quantity)
      * [Distance](https://www.schema.org/Distance)
      * [Duration](https://www.schema.org/Duration)
      * [Mass](https://www.schema.org/Mass) (weight categories??)
    * [Role](https://www.schema.org/Role)
      * [OrganizationRole](https://www.schema.org/OrganizationRole) (EmployeeRole is only child, could we put "Player" etc under here?)
      * [PerformanceRole](https://www.schema.org/PerformanceRole)
    * [Series](https://www.schema.org/Series)
      * [EventSeries](https://www.schema.org/EventSeries) (also child of Event)
  * [Organization](https://www.schema.org/Organization)
    * [LocalBusiness](https://www.schema.org/LocalBusiness)
      * [SportsActivityLocation](https://www.schema.org/SportsActivityLocation) - "A sports location, such as a playing field." No new properties in addition to LocalBusiness.
        * [BowlingAlley](https://www.schema.org/BowlingAlley)
        * [ExerciseGym](https://www.schema.org/ExerciseGym)
        * [GolfCourse](https://www.schema.org/GolfCourse)
        * [HealthClub](https://www.schema.org/HealthClub)
        * [PublicSwimmingPool](https://www.schema.org/PublicSwimmingPool)
        * [SkiResort](https://www.schema.org/SkiResort)
        * [SportsClub](https://www.schema.org/SportsClub)
        * [StadiumOrArena](https://www.schema.org/StadiumOrArena)
        * [TennisComplex](https://www.schema.org/TennisComplex)
    * [Person](https://www.schema.org/Person) - many properties, some interesting ones: [affiliation](https://www.schema.org/affiliation) with value of type Organization, award (value of type Text), birthDate, birthPlace, gender (values of GenderType or text), hasOccupation (values of type Occupation), nationality (values of type Country), memberOf (values of type Organization), role, , . Note that Person has both "name" (inherited from Thing) and "givenName"/"FamilyName".
    * [SportsOrganization](https://www.schema.org/SportsOrganization) - property "[sport](https://www.schema.org/sport)" (value of type text or URL)
      * [SportsTeam](https://www.schema.org/SportsTeam) - properties "[athlete](https://www.schema.org/athlete)" (value of type [Person](https://www.schema.org/Person)), "coach" (value of type [Person](https://www.schema.org/Person)), "gender" (value of type [GenderType](https://www.schema.org/GenderType) or text)