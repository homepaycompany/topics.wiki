# Content
* **0. Objectives**
* **1. Tracking**
* **2. Facebook Ads**
* **3. AdWords Ads**

***

## 0. Objectives

This wiki provides guidelines and best practices for implementing and tracking web advertising campaigns on Facebook Ads and Google Adwords. Before starting a campaign ensure you follow the steps provided in this Wiki

***

## 1. Tracking

Tracking is a key element of advertising campaigns and should follow strict rules.
Every campaign is tracked on Google Analytics at the Campaign Source / Medium / Name / keyword & audience / content level using UTM parameters. 

In order to allow Google Analytics to track the campaign, you need to create a dedicated URL per campaign using the CAMPAIGN URL GENERATOR : https://ga-dev-tools.appspot.com/campaign-url-builder/ , and use this URL as the destination URL for both Facebook and Adwords campaigns.

Use the following rules to fill in each field :
* **Website URL** : page of the website to which you wish to direct the user (ex. www.homepay.fr)
* **Campaign Source** : Facebook or Google
* **Campaign Medium** : Facebook Ads or Adwords
* **Name** : should be structured as Target population(seller / buyer),Objective(ex.acquisition),Message,Page,Time period (ex. Seller,Acquisition,Liquidity,Home page,Mar 2018)
* **Campaign Term** : all keywords used or target audience selected separated by commas (ex. 25-30,Toulouse,Like Immobilier or Vendre cher,Vendre vite,Vente rapide)
* **Campaign Content** : short description of the content used - title, message or image (ex. 'vendez vite')
* If you want to test you campaign link and don't want for it to be tracked on Analytics, add Test at the beginning of the Campaign name (remove it when you are ready)


For a test campaign on Facebook directing to the about page of homepay.fr, for young people living in Toulouse, who like Immobilier and using a image of a boat, it's tracking parameters should be: 
Facebook / Facebook Ads / Test,Seller,Acquisition,Liquidity,Home page,Mar 2018 / 25-30,Toulouse,Like immobilier / Boat

and the URL : 
https://www.homepay.fr/?utm_source=Facebook&utm_medium=Facebook%20ads&utm_campaign=Test%Seller%2CAcquisition%2CLiquidity%2CHome%20page%2CMar%202018&utm_term=25-30%2CToulouse%2CLike%20immobilier&utm_content=boat