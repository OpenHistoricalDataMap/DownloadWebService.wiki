The Logger is it's own little System. I this Wiki Page will be shown, how the Logger works.
(so this is not the Loggers "Documentation", but more a little breakdown on how it works)

***

### The Logger
The Logger itself runs on it's own separate Thread, so it runs separate to everything else. This was done, due to safety that if some other process would be killed, the Logger could still write down what happened.

A Log Entry consists of 4 Parts:
1. The Entry Type (INFO, MESSAGE, ERROR and DEBUG)
2. the Timestap, on which it was created
3. The Service which send the LogEntry
4. The message of the Entry

An example :  
`INFO | 2020-06-03 at 16:07:25 UTC | testRequest-Thread : download done - now converting`


this log entry `informs` us, 
that the `"testRequest-Thread"` (which is a working Request, made by a User over the OfflineViewer App)
was `on the Timestamp "2020-06-03 at 16:07:25 UTC"` 
`done with downloading` the osm File and `is now converting` this File into it's proper map File