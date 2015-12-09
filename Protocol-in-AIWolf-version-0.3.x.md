After the connection to the game server established, the agent waits for the request packets from the server,
and sends the reply packets if necessary.
The request packet is converted into JSON before sending to the agent as shown in the following examples.

|request|when|contents|reply|notes|example|
|:---|:---|:---|:---|:---|:---|
|ROLE|start|request|role in String|reply "none" if no role request|```{"gameInfo":null,"gameSetting":null,"request":"ROLE","talkHistory":null,"whisperHistory":null}```|
|NAME|start|request|name in String|||
|INITIALIZE|start|request,gameInfo,gameSetting|||```{"gameInfo":{"agent":0,"attackVoteList":[],"attackedAgent":-1,"day":0,"divineResult":null,"executedAgent":-1,"guardedAgent":-1,"mediumResult":null,"roleMap":{"0":"POSSESSED"},"statusMap":{"0":"ALIVE","1":"ALIVE","2":"ALIVE","4":"ALIVE","3":"ALIVE"},"talkList":[],"voteList":[],"whisperList":[]},"gameSetting":{"enableNoAttack":false,"maxTalk":10,"playerNum":5,"randomSeed":1449628990771,"roleNumMap":{"BODYGUARD":0,"MEDIUM":0,"WEREWOLF":1,"VILLAGER":2,"SEER":1,"FREEMASON":0,"POSSESSED":1},"votableInFirstDay":false,"voteVisible":true},"request":"INITIALIZE","talkHistory":null,"whisperHistory":null}```|
|DAILY_INITIALIZE|every morning|request,gameInfo,gameSetting||||
|TALK|every day|request,talk updates,whisper updates|talk in String||```{"gameInfo":null,"gameSetting":null,"request":"TALK","talkHistory":[{"agent":4,"content":"VOTE Agent[03]","day":2,"idx":2},{"agent":2,"content":"Over","day":2,"idx":3},{"agent":3,"content":"Over","day":2,"idx":4}],"whisperHistory":[]}```|
|WHISPER|every day after TALK|request,talk updates,whisper updates|whisper in String|werewolf only||
|VOTE|every day before DIVINE except day 0|request,talk updates,whisper updates|agent in JSON(ex.```{"agentIdx":2}```)|||
|DIVINE|every day after TALK/WHISPER|request,talk updates,whisper updates|agent in JSON|seer only||
|GUARD|every day after DIVINE except day 0|request,talk updates,whisper updates|agent in JSON|bodyguard only||
|ATTACK|every day before DAILY_FINISH except day 0|request,talk updates,whisper updates|agent in JSON|werewolf only||
|DAILY_FINISH|every evening|request,talk updates,whisper updates||||
|FINISH|the end of game|request,gameInfo|||```{"gameInfo":{"agent":1,"attackVoteList":[],"attackedAgent":-1,"day":3,"divineResult":null,"executedAgent":3,"guardedAgent":-1,"mediumResult":null,"roleMap":{"1":"SEER","2":"VILLAGER","3":"WEREWOLF","4":"VILLAGER","0":"POSSESSED"},"statusMap":{"1":"DEAD","2":"ALIVE","3":"DEAD","4":"ALIVE","0":"DEAD"},"talkList":[],"voteList":[{"agent":2,"day":2,"target":3},{"agent":3,"day":2,"target":2},{"agent":4,"day":2,"target":3}],"whisperList":[]},"gameSetting":null,"request":"FINISH","talkHistory":null,"whisperHistory":null}```|