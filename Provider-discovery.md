# Provider discovery

## What is provider discovery ?
This service is meant to provide a list of servers registered to me.  
Meaning that clients can use said list to allow easier configuration.  

It provides this information about the provider:  
- A friendly name  
- IP/Domain and Port  
- Country  
- Postal code  

It may provide:
- Additional information on the encryption support
- Additional information on other settings

## How to use it
Query the sources.json [here](http://schule.m-lessmann.de/hwserver/sources.json).

### It's structure is as follows: 
(Fields in brackets are optional!)
```
{

	"servers": [
	
		{
			"name": "Server1",
			"address": "ip or domain",
			"port": 11900,
			"country": "DE",
			"postal": "25486"(,
			"optional": {<optional information(documentation will follow)>})
		}
	
	]
	"nameservers": [
		<NOT YET IMPLEMENTED>
	]

}
```

You may also search for SRV-DNS entries.