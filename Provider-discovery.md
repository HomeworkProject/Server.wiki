# Provider discovery

## What is provider discovery ?
This service is meant to provide a list of servers registered to me.  
Meaning that clients can use said list to allow easier configuration.  

It provides:
- A friendly name of the provider
- Country of the provider
- Postal code

It may provide:
- Additional information such as the Port
- Additional information on the encryption support
- Additional information on other settings

## How to use it
Query the sources.json [here](http://schule.m-lessmann.de/hwserver/sources.json).

It's structure is as follows: 
```
{

	"servers": [
	
		{
			"name": "Server1",
			"address": "ip or domain",
			"port": 11900,
			"country": "DE",
			"postal": "25486"
		}
	
	]
	"nameservers": [
		<NOT YET IMPLEMENTED>
	]

}
```

You may also search for SRV-DNS entries.