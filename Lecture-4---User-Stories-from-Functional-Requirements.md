<< [Back to Top Level Requirements Doc](https://github.com/cooper-ece-366/exempli-gratia/wiki/Requirements-for-Project-Borsa)

User Story Template = “As a [persona], I [want to], [so that].”

# ROB-US-1
Points: 1
As an Investor User,
I want to gain access to the Borsa Web App,
So that I can interact with the App.

Details:
Investor User follows link to Borsa Web App and the MVC app downloads to her web browser.
To start with, we will implement a simple React MVC client app served by container running a web server.

Use Case Components involved:
* web server
* React app
```diff
+ DONE
```


# ROB-US-2
Points: 5
As an Ops User,
I want to configure an API call to download a selection of stock prices from a financial site,
So that the Borsa Service has these data to store in its data store.

Details:
The Ops User needs to configure the Admin portion of the Web App to add this API access.
We can first start with a text file with this information, but it needs to be secure.
Initially dump data to a csv file.

Use Case Components involved:
* Borsa service
* data store
* financial assets from third party (3p) service provider

# ROB-US-3
Points: 3
As an Ops User,
I want to take a file of stock prices and have it uploaded to the Borsa Data Store,
So that the Borsa Service has these data.

Details:
The Ops User drops the csv file in a directory, and the function will upload into the data store.

Use Case Components involved:
* Borsa service
* data store
* financial assets in CSV

