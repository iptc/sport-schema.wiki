An extract of all sports-related classes currently in schema.org (as of 11.0, released in Feb 2020)

Generic parent classes are included where they are needed to show the hierarchy of sports classes.

* Thing
  * Action
    * AchieveAction
      * WinAction
      * LoseAction
      * TieAction
    * ControlAction
      * ResumeAction
      * SuspendAction
    * PlayAction (relevant or not??)
    * TradeAction (for player swaps / transfers?? BuyAction and SellAction are children)
  * CreativeWork
    * Article
      * NewsArticle (with children, but none relevant to us)
      * Report
    * MediaObject
      * ImageObject (??)
      * VideoObject (there's also Clip which might be useful for short videos eg of goals??)
  * Event
    * EventSeries
    * SportsEvent (no children, as yet)
  * Intangible
    * Audience (??)
    * DefinedTerm
      * CategoryCode (??)
    * Enumeration
      * Lots of child terms... 
      * EventAttendanceModeEnumeration (offline vs online)
      * StatusEnumeration
        * EventStatusType (cancelled, postponed, rescheduled, etc)
    * Quantity
      * Distance
      * Duration
      * Mass (weight categories??)
    * Role
      * OrganizationRole (EmployeeRole is only child, could we put "Player" etc under here?)
      * PerformanceRole
    * Series
      * EventSeries (also child of Event)
  * Organization
    * LocalBusiness  
      * SportsActivityLocation 
        * BowlingAlley
        * ExerciseGym
        * GolfCourse
        * HealthClub
        * PublicSwimmingPool
        * SkiResort
        * SportsClub
        * StadiumOrArena
        * TennisComplex
    * SportsOrganization  
      * SportsTeam