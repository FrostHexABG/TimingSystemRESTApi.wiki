All api requests require an `api_key` parameter. This `api_key` must be listed in the config.yml file to allow access to the api.     

### TimingSystem Endpoints

GET `/api/v1/readonly/tracks` - Returns the total number of tracks as well as a list of all track command names.   

GET `/api/v3/readonly/tracks` - Returns the total number of tracks as well as an object with details on each track.     

GET `/api/v2/readonly/tracks/:trackname` - Returns extensive details about the given :trackname      

GET `/api/v2/readonly/tracks/:trackname/withusernames` - Returns extensive details about the given :trackname with minecraft usernames. These usernames may be out of date if the players name has changed since they last played on the server running TimingSystem. For the most accurate usernames, `/api/v1/readonly/tracks/:trackname` should be used and the given uuid converted to usernames with another api.

GET `/api/v1/readonly/players/:uuid` - Returns the TPlayer data for the given UUID. 

GET `/api/v1/readonly/players/:username` - Returns the TPlayer data for the given username.         

GET `/api/v1/readonly/events/running-heats` - Returns an array of running heats. Each heat contains the live scoreboard information for that heat.    

GET `/api/v1/readonly/events` - Returns an array of events.   

GET `/api/v1/readonly/events/results/:eventname` - Returns event results for the given `:eventname`.    

### TimingLeague Endpoints

GET `/api/v4/readonly/leagues` - Returns a list of leagues with basic details.     

GET `/api/v4/readonly/leagues/:name` - Returns details on a certain league.    

GET `/api/v4/readonly/leagues/:name/standings/drivers` - Returns standings for drivers in certain league.    

GET `/api/v4/readonly/leagues/:name/standings/teams` - Returns standings for teams in a certain league.    

GET `/api/v4/readonly/leagues/:name/calendar` - Returns the calendar for a certain league.     

GET `/api/v4/readonly/leagues/:name/team/:team` - Returns the details on a certain team.    

GET `/api/v4/readonly/leagues/:name/categories` - Returns the list of league catagories.    