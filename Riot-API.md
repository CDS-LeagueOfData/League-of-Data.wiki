# Riot API

For each call you can make, fill out the following:  
> Call:  
> Description:  
> Useful for:  



### champion-v1.2
1. Call:  /api/lol/{region}/v1.2/champion   
Description:  Retrieve all champions  
Useful for:  To get a list of all the champion information in the form of the object ChampionDto.  

2. Call: /api/lol/{region}/v1.2/champion/{id}  
Description: Retrieve champion by ID  
Useful for: To get the object ChampionDto of a particular champion. 

### championmastery
1. Call:  /championmastery/location/{platformId}/player/{playerId}/champion/{championId}  
Description: Get a champion mastery by player id and champion id. Response code 204 means there were no masteries found for given player id or player id and champion id combination. (RPC)    
Useful for:  To get the ChampionMasteryDTO object of the combination of the player id and champion id. 

2. Call:  /championmastery/location/{platformId}/player/{playerId}/champions  
Description:  Get all champion mastery entries sorted by number of champion points descending (RPC)  
Useful for:  To get a list of the ChampionMasteryDTO objects of a player id.

3. Call:  /championmastery/location/{platformId}/player/{playerId}/score  
Description:  Get a player's total champion mastery score, which is sum of individual champion mastery levels (RPC)  
Useful for:  To get the int value of a player's total champion mastery score. 

4. Call:  /championmastery/location/{platformId}/player/{playerId}/topchampions  
Description:  Get specified number of top champion mastery entries sorted by number of champion points descending (RPC)  
Useful for:  To get a list of the ChampionMasteryDTO objects of a player id. 


### current-game-v1.0
1. Call:  /observer-mode/rest/consumer/getSpectatorGameInfo/{platformId}/{summonerId}    
Description:  Get current game information for the given summoner ID. (REST)   
Useful for:  Get the CurrentGameInfo object for the given summoner ID.    

### featured-games-v1.0
1. Call:  /observer-mode/rest/featured    
Description:  Get list of featured games. (REST)    
Useful for:  Get the FeaturedGames object.    

### game-v1.3
1. Call: /api/lol/{region}/v1.3/game/by-summoner/{summonerId}/recent    
Description: Get recent games by summonerID    
Useful for: Returns GameDto which contains RawStatsDto (assists, kills, gold, minionsKilled, deaths, damageDealt...)

### league-v2.5
1. Call: /api/lol/{region}/v2.5/league/by-summoner/{summonerIds} 
Description: Contains league information like queue type, tier...   
Useful for: Returns a Mapping to a the list LeagueDto which contains division, losses, wins, playstyle(solo,squad,team)...     

### lol-static-data-v1.2
1. Call: /api/lol/static-data/{region}/v1.2/champion   
Description: retrieves champion list   
Useful for: returns ChampionDto which has SpellDto (cooldown, effect, range) and StatsDto (attackDmg, speed, crit, mp

2. Call:  /api/lol/static-data/{region}/v1.2/champion/{id}    
Description:  retrieves champion by id  
Useful for: returns ChampionDto with SpellDto + StatsDto  

3. Call:  /api/lol/static-data/{region}/v1.2/item   
Description:  retrieves item list   
Useful for: returns ItemDto which has BasicDataStatsDto (flatArmorMod, PercentLifeStealMod...)   

4. Call:  /api/lol/static-data/{region}/v1.2/item/{id}    
Description:  retrieves item by unique id   
Useful for: returns ItemDto with BasicDataStatsDto        

5. Call:  /api/lol/static-data/{region}/v1.2/map     
Description:  retrieves map data        
Useful for: returns MapDataDto (mapID, mapName)      

6. Call:  /api/lol/static-data/{region}/v1.2/mastery      
Description:  retrieves mastery list      
Useful for: returns MasteryDto (id, name, description)       

7. Call:  /api/lol/static-data/{region}/v1.2/mastery/{id}    
Description:  retrieves mastery item by its unique id    
Useful for: returns MasteryDto   

8. Call:   /api/lol/static-data/{region}/v1.2/rune   
Description:  retrieves rune list   
Useful for: returns RuneDto which has BasicDataStatsDto (flatArmorMod, flatCritDmg, percentSpellVamp...)  

9. Call:  /api/lol/static-data/{region}/v1.2/rune/{id}   
Description:  retrieves rune by its unique id   
Useful for: returns RuneDto with BasicDataStatsDto   
 
10. Call:  /api/lol/static-data/{region}/v1.2/summoner-spell   
Description:  retrieves summoner spell list   
Useful for: returns SummonerSpellDto (cooldown, cost, effect, range)   

11. Call:  /api/lol/static-data/{region}/v1.2/summoner-spell/{id}   
Description:  retrieves summoner spell by id   
Useful for: returns SummonerSpellDto    

### lol-status-v1.0
1. Call:/shards 
Description: retrieves list of shards (of server regions) 
Useful for:  getting server call tags of all regions (ex. na1)

2. Call: shards/{shard} 
Description: retrieves status of shard in parameter
Useful for:  finding real time data about a specific server's uptime

### match-v2.2
1. Call: /api/lol/{region}/v2.2/match/{matchId}    
Description:  retrieve match by match ID    
Useful for:  returns MatchDetail which has Participants (champId, masteries, runes) and Team (dragonKills, inhibitorKills, towerKills)   

### matchlist-v2.2
1. Call:  /api/lol/{region}/v2.2/matchlist/by-summoner/{summonerId}   
Description:  retrieve match list by summonerId    
Useful for:  returns MatchReference (champ, lane, role)    

### stats-v1.3
1. Call:  /api/lol/{region}/v1.3/stats/by-summoner/{summonerId}/ranked       
Description:  get ranked stats by summonerID    
Useful for:  returns RankedStatsDto which has ChampionStatsDto/AggregatedStatsDto (averageAssists, aveKills, totalKills, killingSpree...)

2. Call:  /api/lol/{region}/v1.3/stats/by-summoner/{summonerId}/summary   
Description: get player stats summaries by summonerID    
Useful for:  returns PlayerStatsSummaryDto which has AggregatedStatsDto   

### summoner-v1.4
1. Call:  /api/lol/{region}/v1.4/summoner/{summonerIds}
Description:  get summoner objects by summoner id
Useful for:  returns SummonerDto which is useful for storing certain players with their IDs.

2. Call:  /api/lol/{region}/v1.4/summoner/by-name/{summonerNames}
Description:  get summoner objects by summoner Name
Useful for:  returns the summoner's ID, name, profile icon ID, last time the profile was updated, and level.

3. Call:  /api/lol/{region}/v1.4/summoner/{summonerIds}/masteries
Description:  retrieves mastery information of a specific summoner (by ID)
Useful for:  returns the full list of masteries used by a summoner (sorted by page)

4. Call:  /api/lol/{region}/v1.4/summoner/{summonerIds}/name
Description:  returns summoner names associated with a specific ID
Useful for:  If all you need is the summoner's name, this call is very specific

5. Call: /api/lol/{region}/v1.4/summoner/{summonerIds}/runes
Description:  returns RunePagesDto, a collection of runes pages associated with a summonerID
Useful for:  getting the runes of a specific summonerID

### team-v2.4
Call: /api/lol/{region}/v2.4/team/by-summoner/{summonerIds}
Description:  Contains createDate, assists, deaths, win, kills, averageGamesPlayed opposingTeamKills, opposingTeamName...
Useful For:  returns mapping to list TeamDto. Finding a teams information through summonerIDs separated by commas.

### tournament-provider-v1
Call:  
Description:  
Useful for:  