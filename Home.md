# Kount PHP

This document explains setting and storing configuration and making a collection call to Kount.

## Config.ini

The config.ini holds specific merchant settings
* iniMerchantID = This is the merchantID given to the merchant at account creation
* API Key = this is assigned to the merchant by Client Success.  
* Kount Access Environment - during the boarding process, Merchants may use a test environment while getting everything up and running. Once the service behaves as expected, the merchant can migrate to the production environment.

## Settingsloader.php

Rather than loading variables from a config file at the beginning of each php page, I decided I would create a single page to be included. 

The settingsloader performs the following functions:
1. Parses the config.ini 
2.  assigned the following variables from the config file (this information is gotten from Kount)
* $merchant_id
* $server_name
* $api_key
* Environment
3.  Based on the Environment, it sets
* $KAServerName (this is the Kount Access Server name if using the Kount Access SDK)
* $CollectionServer (this is the URL used to make a collection)
* $ImageServer (this is the URL to retrieve the 1x1 pixel image for a collection)

## Index.php
A very simple page that loads the settings with the settingsloader and then makes a collection call using the defined variables within the settingsloader

