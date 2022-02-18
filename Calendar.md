# Retrieving matches

Each of the following methods returns a list of cevlib.calendar.CalendarMatch objects. Most matches (mostly past matches and matches in the near future) can be easily cast:

```python
match = await matches[0].toMatch() # returns None if couldn't be cast
if x:
    print(await x.cache())
``` 

## Get matches that are displayed on the "Game Hub"
```python
import asyncio
from cevlib.calendar import Calendar

async def main():
    matches = await Calendar.UpcomingMatches() # get approximately 10 upcoming (or running) games
    # these matches are displayed on cev.eu under "GameHub/Match List"
    print(matches)

    matches = await Calendar.RecentMatches() # get approximately 10 recently finished games
    # these matches are displayed on cev.eu under "GameHub/Recent Results"
    print(matches)

    matches = await Calendar.UpcomingAndRecentMatches() # get both Upcoming & Recent matches (faster than running them separately)
    # these matches are displayed on cev.eu under "GameHub"
    print( matches )

asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
asyncio.run(main())

```

## Get matches of a specific month
```python
matches = await Calendar.MatchesOfMonth(3, 2022) # get all matches of March 2022
print(matches)
```