```
https://www.football-data.org/v2/{endpoint}?{params}
```

## Endpoint mappings for all resources

(Sub) Resource | URI | Mapping
-:| -:| -
Competitions | /v2/competitions/ | League
Competition | /v2/competitions/{id} | League
Team | /v2/competitions{id}/teams | TeamList
Standings | /v2/competitions/{id}/standings | Standings
Scorers | /v2/competitions/{id}/scorers | Scorers
Match | /v2/matches/{id} | Match
Match | /v2/matches | 
Match | /v2/teams/{id}/matches | Team
Team | /v2/teams/{id} | TeamSummary
Areas | /v2/areas/ | 
Areas | /v2/areas/{id} | 
Player | /v2/players/{id}/matches | Player
Player | /v2/players/{id} | PlayerSummary
