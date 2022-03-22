[< back to wiki top <](https://github.com/cooper-ece-366/exempli-gratia/wiki)
# Business Outcomes
## User Requirements

[[/images/Project_Borsa-General_Use_Case_Diagram.drawio.png|Borsa General Use Case Diagram]]
[[/images/Project_Borsa_Use_Case_Drill-Down_2.drawio.png|Borsa General Use Case Diagram - Drill Down 2]]

_in no particular order_

* (UR-1) App for an novice investor who would like to keep track of her financial asset portfolio, e.g., stocks, bonds, and other investments
* (UR-2) The investor will be able to understand the progress in value of the assets over time
* (UR-3) Based upon the performance, the investor would be able understand some basic technical analyses on these investments, e.g., 200 day moving average, Bollinger Bands, RSSI, etc
* (UR-4) Financial assets prices will be uploaded at the end of each trading day as csv files and/or accessed directly via API at the end of each trading day. Therefore, the data will only be current to the close prices at the last trading day. OPTIONAL: Use available API.
* (UR-5) Scrap news related to the user's financial assets to provide information and insight about the market.
* (UR-6) The user will be presented with strategy recommendations on whether to buy, sell, or hold a stock. 
* (UR-7) Based on the individual asset portfolio, the user will see recommended stock/bond/investment choices.
* (UR-8) The investor will be able to perform ad hoc analysis and receive reports of the outcome.
* (UR-9) The user will be able to securely sign onto their account using a form of verification.
* (UR-10) The user will be able to search for investment opportunities by category (e.g. electric vehicles, blockchain)
* (UR-11) The user can change displays and dashboard widgets via settings (e.g. font size, color scheme, charts, colorblind support) 
* (UR-12) The user will be able to open multiple trading accounts, such as subaccounts, to divide their portfolio.
* (UR-13) The user will have access to news and articles written by financial experts to inform user about different industries and stocks.
* (UR-14) The user will be able to track an investment they are interested in before investing in it.
* (UR-15) The user, based on analysis, will have a projected growth of their portfolio as well as the growth of specific key stocks.
* (UR-16) The user will be able to share articles they find on the app or their portfolio to social media and/or various messaging applications.
* (UR-17) The user will be notified via email when a drastic change to their portfolio occurs  
* (UR-18) The user will be able to download and read SEC forms 
* (UR-19) Ops User will gather all CSV file documents representing asset prices for the Borsa Service and make it available to the Borsa Services.
* (UR-20) Ops User will generate an API key to securely and automatically upload CSV file documents representing asset prices for the Borsa Service and make it available to the Borsa Services via an API path. 


## System Requirements
* (SR-1) The investor will use the app via a web or mobile browser
* (SR-2) Historical asset prices will be stored in a database
* (SR-3) Application will support document based information on stock prices, bond prices, etc 
* (SR-4) Stock prices, bond prices, commodity prices, currency prices, and SEC forms will all be optionally obtained through automated API calls as well
* (SR-5) Have API endpoint for uploading CSV files and specifying file type (stock,bond,....)
* (SR-6) Database service (mySQL, postgreSQL, CSV etc.)
* (SR-7) Exposed functions for API i/f interface
* (SR-8) Database backup



# User Profiles (Role)
* The investor
* The system administrator

# Functional Requirements
* (FR-1) Requirement: From UR-1, the user will enter a list of instruments/assets as well as the quantity, purchase price, and purchase date. <br>
** (FR-1-A) Assumption(s): The instruments are publicly available in the United States. <br>
* (FR-2) Requirement: From UR-6, the user will select stocks to follow and receive strategy advice on. Utilizes list from FR-1. <br>
* (FR-3) Requirement: Requirement from FR-1. Need the list of instruments/assets the user is interested in. <br>
* (FR-4) Requirement: From UR-4, the financial asset prices will be appended to the database at the end of each trading day. <br>
* (FR-5) Requirement: Based on FR-1, implement an algorithm that finds similar investment choices based on the field of interest of the user. <br>
** (FR-5-A) Assumption(s): The market information is available for searching and ranking for recommendations. <br> 
* (FR-6) Requirement: Based on UR-8, certain types of analysis will be implemented based on the asset data in the past. <br>
* (FR-7) Requirement: From UR-9, the user will be able to sign in using their Google account. <br>
** (FR-7-A) Assumption(s): The user will have a preexisting Google account that they have access to. <br>
* (FR-8) Requirement: From UR-10, the user will be able to complete keyword queries to sort and categorize available investments, ranked by category and recommendation. <br>
* (FR-9) Requirement: From UR-11, the user can access a settings menu to edit the app's display characteristics. <br>
* (FR-10) Requirement: From UR-12, the user can view a dropdown list of their different portfolios. <br>
* (FR-11) Requirement: From UR-12, a collective view will be available to the user to view multiple portfolios at the same time and compare different assets between sub accounts. <br>
* (FR-12) Requirement: From UR-13, a list of popular articles will be shown on the same page as the portfolio to allow user to see any major headlines. The user will have the option to then see news specific industries/stocks. <br>
* (FR-13) Requirement: From UR-15, sophisticated contemporary methodology will be utilized to produce the necessary projections. Examples include quantitative finance principles and algorithms.
* (FR-14) Requirement: From UR-16, a share button will be next to each article and the user's portfolio to allow them to share whatever they want to various platforms.
* (FR-15) Requirement: From UR-15, a checkbox will be added to a given investment which will allow the user to make the investment a paper trade.
* (FR-16) Requirement: From UR-17. Assumptions: The email address noreply.projectborsa@gmail.com is available and linked to the application
* (FR-17) Requirement: From UR-14, when the user finds a product that they are interested in, they will be able to indicate it by pressing the track button.
* (FR-18) Requirement: From SR-3 and SR-5, implement an endpoint to make gathered documents and CSV files available for Borsa service
* (FR-19) Requirement: From SR-4, implement the usage of any possible APIs for easier retrieval of data 
* (FR-20) Requirement: From SR-4, implement APIs that support the retrieval of non-numerical documents
* (FR-21) Requirement: Maintain a backup archive of the previous data used to help maintain a temporal view of prices
* (FR-22) Requirement: Have daily stocks prices available 
* (FR-23) Ability to upload to and update asset prices in data store
* (FR-24) Methods for stocks, bonds, commodities, currencies, and SEC forms
* (FR-25) Requirement: The user provides input to Borsa Website and receives personalized outputs <br>
** (FR-25-A) Assumption: Borsa Web App processes user input taken from Borsa Website and returns corresponding output for the website to display to the user. <br>
* (FR-26) Requirement: The user views information on products they are interested in by accessing the website <br>
** (FR-26-A) Assumption(s): The information is searchable through keywords <br>
** (FR-26-B) Assumption(s): Recommended product, or product that may catch the user’s interest will be displayed on the main page for the user <br>



# Non-Functional Requirements
* NFR-1: Add logout() to social-login subsystem for borsa-service to invalidate the access_token. Right now the accessToken is never invalidate so if a MITM attach gets the bearer token, they can easily log in.

# Use Cases
* (UC-1): From FR-1, the user will go to the address https://BORSA.com, choose sign-up to create their account and register. <br>
** Assumption(s): The domain name is selected, owned, and configured for this app's use. <br>
** [Link to definition page](https://github.com/cooper-ece-366/exempli-gratia/wiki/(US-1):-Purchase-the-domain-name) <be>
* (UC-2): From FR-2, the user will be presented with analyst ratings on the stock and an overall strategy recommendation. <br>
* (UC-3) The user can maneuver to the news recommendation page of the app and be informed about current market movements related to the user's assets. <br>
* (UC-4) From FR-4, the user can get the recommendations of assets similar to what they own/monitor, which can be helpful for future investment. <br>
* (UC-5) From FR-6, the user can request data analysis on certain assets and receive assessment reports for further investment. <br>
* (UC-6) From FR-7, the user can sign-in/sign-up for their account on any browser using their Google account. <br>
* (UC-7) From FR-8, the user can search and browse various investment opportunities available, and will have the option to sort by relevance, category, and recommendations based on previous assets. <br>
* (UC-8) From FR-12, the user will be able to click some stock/cryptocurrency and see news/analysis specific to the asset. <br>
* (UC-9) From FR-13, the application for stock projections will be the last item to be completed.
* (UC-10) From FR-14, the user will be able to click on the share button and various social media and messaging applications will be shown and the user can choose whichever one they like to share to.
* (UC-11) From FR-16 When a change in the portfolio is drastic the user will get an email from noreply.projectborsa@gmail.com to notify them

# User Stories <AGILE BACKLOG> <br>
* (US-1): From UC-1, purchase the domain name <br>
* (US-2): From UC-1, configure domain name into the cloud provider of choice (See UC-?) <br>
* (US-3): From UC-2, implement a CSV source or an API for stock analyst rating data (examples: Yahoo Finance, Algoseek, etc). <br>
* (US-4): From UC-2, mine different stock rating data sources to create an overall strategy recommendation. <br>
* (US-5): From UC-3, scrap news from different sources to present news recommendations. <br>
* (US-6): From UC-4, collect the market information and sort them based on the types/fields. <br>
* (US-7): From UC-4, develop an algorithm that ranks the assets and makes recommendations based on the user asset portfolio. <br>
* (US-8): From UC-6, use the Google Sign-in API and set up front end routing capabilities for the login process. <br>
* (US-9): From FR-8, build a filtering tool for searching by category or keyword. <br>
* (US-10): From FR-9, implement dashboard GUI, css packages. <br> 
* (US-11): From UC-4, cluster stocks to understand degrees of similarity and give recommendations with a machine learning method. <br>
* (US-12): From UC-2, use clustering method to predict likely performance of stocks (e.g. spike and slab method). <br>
* (US-13): From UC-8, users can rate the articles and the system can recommend articles based on popularity and relevance. <br>
* (US-14): From UC-9 users will be able to look at the diagrams of the stock projections to affirm that they match their desired risk/return tolerance.
* (US-15): From UC-11 Implement a watcher that for all accounts with a certain change in value since last update to notify the user's email about the change.
* [ROB-US-1](https://github.com/cooper-ece-366/exempli-gratia/wiki/Lecture-4---User-Stories-from-Functional-Requirements)

Convert each User Story above [here](https://github.com/cooper-ece-366/exempli-gratia/wiki/User-Stories-Template)