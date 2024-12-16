This page describes how to request personal API tokens for use by the project's parsers, as not all API access can be done anonymously without them. By declaring environment variables named like the headings below, the associated parsers will make use of them.

## ENTSOE_TOKEN

1. Register on the platform: https://transparency.entsoe.eu/dashboard/show
2. Send an email to transparency@entsoe.eu with “Restful API access” in the subject line. Indicate the email address you entered during registration in the email body. 
3. Once access has been granted, users will find, after logging in, their token under Account Settings on TP.

Full information at https://transparencyplatform.zendesk.com/hc/en-us/articles/12845911031188-How-to-get-security-token

## ENTSOE_REFETCH_TOKEN

For local development you can set this to the same value as the ENTSOE_TOKEN as different token is only needed for the Electricity Maps backend.

## RESEAUX_ENERGIES_TOKEN

1. Register at https://opendata.reseaux-energies.fr/pages/accueil/
2. Add a key at https://odre.opendatasoft.com/account/api-keys/


## ELEXON_TOKEN

1. Register at https://www.elexonportal.co.uk/news/latest?cachebust=kzqna6qyz3
2. Click on "My Profile" and get your token denoted as "Scripting Key"

Full information at https://www.elexon.co.uk/documents/training-guidance/bsc-guidance-notes/bmrs-api-and-data-push-user-guide-2/

## ESIOS_TOKEN

To use API you must request a personal token by mailing to consultasios@ree.es, due to public current token changes often.
https://www.esios.ree.es/en/page/api

## PJM_TOKEN

Sign-in at https://apiportal.pjm.com/

## EIA_KEY

https://github.com/systemcatch/eiapy#setting-up-your-api-key
