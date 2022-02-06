[< back to wiki top <](https://github.com/cooper-ece-366/exempli-gratia/wiki)
# Business Outcomes
## User Requirements

[[/images/Project\ Borsa\ -\ General\ Use\ Case\ Diagram.drawio.png[Borsa General Use Case Diagram]]

_in no particular order_

* (UR-1) App for an novice investor who would like to keep track of her financial asset portfolio, e.g., stocks, bonds, and other investments
* (UR-2) The investor will be able to understand the progress in value of the assets over time
* (UR-3) Based upon the performance, the investor would be able understand some basic technical analyses on these investments, e.g., 200 day moving average, Bollinger Bands, RSSI, etc
* (UR-4) Financial assets prices will be uploaded at the end of each trading day as csv files and/or accessed directly via API at the end of each trading day. Therefore, the data will only be current to the close prices at the last trading day.
* (UR-5) Scrap news related to the user's financial assets to provide information and insight about the market.
* (UR-6) The user will be presented with strategy recommendations on whether to buy, sell, or hold a stock. 
* (UR-7)
* (UR-8)
* (UR-9)
* (UR-10)
* (UR-11)
* (UR-12)
* ...

## System Requirements
* (SR-1) The investor will use the app via a web or mobile browser
* (SR-2) Historical asset prices will be stored in a database

# User Profiles (Role)
* The investor
* The system administrator

# Functional Requirements
* (FR-1) Requirement: From UR-1, the user will enter a list of instruments/assets as well as the quantity, purchase price, and purchase date.
** (FR-1-A) Assumption(s): The instruments are publicly available in the United States.
* (FR-2) Requirement: From UR-6, the user will select stocks to follow and receive strategy advice on. Utilizes list from FR-1. 
* (FR-3) Requirement: Requirement from FR-1. Need the list of instruments/assets the user is interested in.
* (FR-4) Requirement: From UR-4, the financial asset prices will be appended to the database at the end of each trading day

# Non-Functional Requirements

# Use Cases
* (UC-1): From FR-1, the user will go to the address https://BORSA.com, choose sign-up to create their account and register. <br>
** Assumption(s): The domain name is selected, owned, and configured for this app's use. <br>
** [Link to definition page](https://github.com/cooper-ece-366/exempli-gratia/wiki/(US-1):-Purchase-the-domain-name) <be>
* (UC-2): From FR-2, the user will be presented with analyst ratings on the stock and an overall strategy recommendation. <br>
* (UC-3) The user can maneuver to the news recommendation page of the app and be informed about current market movements related to the user's assets.

# User Stories <AGILE BACKLOG> <br>
* (US-1): From UC-1, purchase the domain name <br>
* (US-2): From UC-1, configure domain name into the cloud provider of choice (See UC-?) <br>
* (US-3): From UC-2, implement a CSV source or an API for stock analyst rating data (examples: Yahoo Finance, Algoseek, etc). 
* (US-4): From UC-2, mine different stock rating data sources to create an overall strategy recommendation. 
* (US-5) From UC-3, scrap news from different sources to present news recommendations. 