# The business of building games

It will not matter how good your game design is if you cannot get the game built, distributed, marketed, sold, and supported. We will not cover all of these steps in details. We will focus on getting the game built, and how that fits into the larger view. Building a game can be viewed through to interacting lenses:

- Roles
- Process

## Game fundamentals revisited

The choice of process and team composition will be affected by several factors. Driving at least some of these decisions are the fundamental goals of our game:

- experience
- genre
- story
- character
- mechanics

For example, when we make a game 3D (or VR), there should be a reason. Most commonly, we are attempting to create a more immersive experience. We may also wish to support some mechanic or effect that makes sense in the context of our game. We may not know all of the answers when we begin development, but those we know should inform our initial organization. Likewise, the team and process choices we make will impact the design choices we make during development.

## Designing your game

Games are like other software because:

- user and market are central drivers
- platform and purpose are inextricably linked

They are different because:  

- need or purpose drive the development of most software. Games are assumed to be for entertainment, though this is changing.  
- the business side of game development resembles the movie industry as much as commercial software development. As game technology plays a bigger role in television and film production, overlaps are likely to increase.
- the user experience is the primary driver of game requirements, often in terms of a character or story. As mentioned before, other business drivers may serve to balance user considerations.
- games often have a higher risk profile. 

Generally we start our game with a concept (e.g. one page GDD or pitch sheet). From there, development approach varies widely with designer, studio, and type of game. For example, Bethesda are open world RPG specialists. According to Todd Howard, they always start their game design with the map. Other common starting points are:

- characters
- quest(s)
- primary mechanic
- art style (though you really need some of the above to have something to draw).

Assuming user experience is your primary driver, it is probably best to begin with what you see as the discriminator between your game and others in the genre. Is it compelling story? Start with characters and story. Is your priority to set a certain mood? Perhaps start with sample levels and art style. You will generally not get far before beginning to consider the other factors, but having a place to start should smooth planning and early development.

## Genres

Speaking of genres, knowing which one (or ones) your game will be primarily described as will help both design and marketing. You need not feel overly constrained by a genre, but potential players may have expectations of your game based on the perceived genre. Understanding how and when you plan to meet -- or violate -- those expectations can be important to your game's success, and help with early design.

For example, users expect horror games to be suspenseful, and frightening. Dark interiors and jump scares are expected. Beginning your design with levels, art, and hazards is natural. It is also an opportunity to surprise users. Dying Light eschewed the classic horror game art style for a more realistic presentation common in coop shooters.

One difficulty in selecting a genre is agreeing on a classification. Here are just a few examples:

https://www.idtech.com/blog/different-types-of-video-game-genres

https://tvtropes.org/pmwiki/pmwiki.php/Main/VideogameGenres

https://mirillis.com/blog/en/complete-list-of-game-genres/

https://boardgamegeek.com/wiki/page/Video_Game_Guide_to_Genres

In the end, it is probably best not to get too focused on getting this perfect. The important thing is to put your game in context of those that users and publishers will see as similar (i.e., competitors).

## Publishers and Developers

Publishers have a larger role in video game creation than many realize. Publishers often provide funding to finish (or even start) a game, and may provide the concept and intellectual property. They are generally responsible for marketing, packaging, and distribution of the finished product, licensing of rights to music or other assets, and promotion of the game through media and appearances. The publisher's goal is to realize a return on their investment. If the publisher has provided significant funding for a game, they may be heavily involved in the development process.

Developers create games. Concepts may come from the developer or be handed down from the publisher. In addition to the creative and technical aspects of game development, developers are responsible for testing and quality assurance, and providing support to sales, marketing, and public relations.

### Pitching a game

There will be variations in the process depending on who is being pitched and why, but there are some commonalities. The process typically begins with a pitch document -- a brief description of each of the game's main areas of design. Whenever possible the pitch should include rationale for the decisions made. Typically this will include:

- game title
- genre
- intended platform(s)
- target audience
- target esrb rating
- premise (1-2 sentences)
- game summary (1-2 paragraphs)
- backstory and game world
- gameplay mechanics
- characters
- mission and story progression
- features and gameplay highlights
- technology highlights
- art and audio highlights
- competitive analysis
- team, budget, and schedule overview.

This level of detail generally requires a (potential) client who has expressed interest in a game idea. Getting to this point ofen requires a strong "elevator pitch", a one-sheet, and if possible a short demo or concept piece.

## Roles

[The Door Problem](http://www.lizengland.com/blog/2014/04/the-door-problem/)

Game development roles change all the time. Studios and technology provide the ability to outsource or accelerate many aspects of the development process.

How do we design a game? What are the units of work?
How do we plan to implement a design? Scrum? Story points?

### Production Roles

Producer, Executive Producer, Associate Producer

### Art

Art Director, Lead Artist, Concept Artist, World Builder/Level Designer, Asset Artist, Animator, Technical Artist, Marketing Artist.

Assignment: pick a role and a game you like, and find someone who did that thing for that game. Learn what you can about them and write a page. (It may be easier to search a role and filter for a game you like.)

### Engineering

Technical Director, Lead Engineer, Engineer (Sound, Networking, Graphics, Tools, AI, ...)

"... game engineers [in every specialty] require knowledge in programming languages, operating systems, compilers, debuggers, and application programming interfaces (APIs)."[FGD]

### Design

Creative Director, Lead Designer, Designer, Writer.

### Quality Assurance and Testing

One of the easier jobs to get in the industry.
Lead QA Tester, QA Tester.

### Corporate

Marketing and Public Relations, Creative Services (packaging and materials), Sales, Accounting, Legal, and many, many more.

## Organization and Team-building

Team and project management is similar to other endeavors with the additional challenge that teams come from a range of different backgrounds and specialties. Working vocabulary, culture, and priorities may be very different from one group to another.

## Production Cycle

A game will typically go through a number of these cycles (e.g. first playable prototype, core features, more features, more levels, stretch features, and on it goes). Try to go through a cycle every few sprints.

### Preproduction

Concept, project requirements (compare to software requirements), project plan, risk assessment.

### Production

Implementation plan, progress tracking, risk assessment

### Testing

(Note that this process may be different for online games)

- Validation
- Release

### Postproduction

Postmortem, archive plan

## Architecture:

- scenes and scene management
  - level-based
  - aspect-oriented
  - load profiles to manage loading and unloading
- cameras
    culling mask lists layers seen by a given camera
    [Using multiple cameras](http://blog.theknightsofunity.com/using-multiple-unity-cameras-why-this-may-be-important/)
    clear flags: depth and color buffers

## Implementation

- layers help with cameras, updates, loading, etc.

## Resources

[Game Programming Patterns](http://gameprogrammingpatterns.com)

[FGD]: Fundamentals of Game Development, Heather Maxwell Chandler and Rafael Chandler.

[GDV] "A Game Design Vocabulary", Anna Anthropy and Naomi Clark.
