The problem we're trying to solve:

It's difficult to make a horizontally scalable location based platform.

When you should use Fare:

1. Pokemon Go style games
    1. High numbers of NPC'sp wandering around, HIGH numbers of location based queries. Not much state.
    2. Heavy read / almost no writes

2. Geocaching style locations
    1. 50/50 read, writes
    2. I leave something for someone else to find, etc

3. Simulations
    1. Think game of life on steroids. Programmable worlds where creatures interact
    2. Low read / writes, heavy computation

4. Location based chat apps
    1. Either emergent or placed nexuses


#### Ideas
1. Database of POI
2. Digital map representation
3. 
