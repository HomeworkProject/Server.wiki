# Syntax-Help for Syntax version 1.0.0.X
##### Last updated: 2016-06-17T19:40:00+0200

This is the Syntax and command information for unencrypted TCP connections to the server  
- Default tcp-plaintext-port is 11900  
- Messages end with ```CRLF``` or ```LF```
- Communication is in valid JSON [see JSON.org](http://json.org)  
- Command is a sample of what the client should send  
- Response is the response of the server if successful  
  
  
## ___WARNING_SERVER_RESPONSES_MAY_CHANGE_SOON___
Due to upcoming protocol changes, e.g. the Communication IDs the following can be considered deprecated!  
(Of course excluding the syntax version check!)
  
## Status:
The server provides status information in almost every response  
As expected it will be embedded into JSON with two fields:  
- "status"\<int\> from [Status.java](https://github.com/MarkL4YG/Homework_Server/blob/Latest/src/main/java/de/mlessmann/network/Status.java)  
- "status_message"\<String\> from [Status.java](https://github.com/MarkL4YG/Homework_Server/blob/Latest/src/main/java/de/mlessmann/network/Status.java)

## Error:
Just like the status the server may send error information:  
- "type"\<String\> WILL BE "error"
- "error"\<String\> errorType
- "error_message"\<String\> guess what this is  
  
##### Additions in 1.0.0.1
* Permission-Errors (insuff-perm) will use status 403(FORBIDDEN)
* Permission-Errors will provide a "perm" key which indicates the permission failed on  
e.g. ```"perm": "has:hw_add"```  .  

###### .  

## ::IMPORTANT: ALWAYS CHECK THE SERVERs SYNTAX VERSION!::  

###### . 

## GetInfo
### Protocoll information
#### Command
(this command is guarranteed to be accepted ALWAYS by ANY Server version)
```
{  
	"command": "getInfo",  
	"cap": "proto"  
}  
```
 OR
```
 "protoInfo"
```
(THIS is the ONLY case in which non-json is accepted!)

#### Response:
Response will ALWAYS contain AT LEAST this:
```
{
	"protoVersion": "MAJOR.MINOR.RELEASE.BUILD"
}
```
##### Details on if something does not match:  
- MAJOR: NONE or at least one critical of the commands is compatible
- MINOR: Some or major part of commands are INCOMPATIBLE  
- RELEASE: Not all commands () are supported, but those who are should work (DOES NOT MEAN IT'S COMPATIBLE!)  
- BUILD: Some aditional commands or parameters may be available  


## Set group
(IDs for testinstance: "test_1", "test_2")
### Command:
```
{
	"command": "setgroup",
	"parameters": ["<groupident>", "<unused>", "<unused>"]
}
```
### Response:
```
{
	<STATUS_OK>
}
```

## Add a HomeWork
### Command:
```
{
	"command": "addhw",
	"homework": {<HomeWork-Object>}
}
```
### Response:
```
{
	<STATUS_CREATED>
}
```

## Get a HomeWork by date
### On X
#### Command
{
	"command": "gethw",
	"date": [(int)yyyy, (int)MM, (int)dd]
}

### Between X and Y
#### Command:
{
	"command": "gethw",
	"fromdate": [(int)yyyy, (int)MM, (int)dd],
	"todate": [(int)yyyy, (int)MM, (int)dd]
}

### Response
```
{
	<STATUS_OK>,
	"type": "hw_array",
	"payload": [<ARRAY_OF_HOMEWORK>]
}
```
## Delete a HomeWork
```
{
	"command": "delhw",
	"date": [<see above>],
	"id": "<id from HomeWork-Object>"
}
````

# TODO: Add more information and commands  
