This page describes how to request personal API tokens for use by the project's parsers, as not all API access can be done anonymously without them. By declaring environment variables named like the headings below, the associated parsers will make use of them.

## ENTSOE_TOKEN

1. Register on the platform: https://transparency.entsoe.eu/dashboard/show
2. Send an email to transparency@entsoe.eu with “Restful API access” in the subject line. Indicate the email address you entered during registration in the email body. 
3. Once access has been granted, users will find, after logging in, their token under Account Settings on TP.

Full information at https://transparencyplatform.zendesk.com/hc/en-us/articles/12845911031188-How-to-get-security-token

## RESEAUX_ENERGIES_TOKEN

1. Register at https://opendata.reseaux-energies.fr/pages/accueil/
2. Add a key at https://odre.opendatasoft.com/account/api-keys/

## ESIOS_TOKEN

To use API you must request a personal token by mailing to consultasios@ree.es, due to public current token changes often.
https://www.esios.ree.es/en/page/api

## EIA_KEY

https://github.com/systemcatch/eiapy#setting-up-your-api-key

## Not yet documented

- FINGRID_TOKEN
- NED_TOKEN
- EMAPS_NORDPOOL_USERNAME
- EMAPS_NORDPOOL_PASSWORD
- TR_USERNAME
- TR_PASSWORD

## Environment variables no longer used

This is a list of previously used environment variables that are no longer used.

- ENTSOE_REFETCH_TOKEN (stopped being used [here](https://github.com/electricitymaps/electricitymaps-contrib/pull/6312/files#diff-3f4424ecd90d00a01ca118800343e91f068c9a7ead74f236ef75a82f23e9dbb9L490))
- ELEXON_TOKEN (stopped being used [here](https://github.com/electricitymaps/electricitymaps-contrib/pull/6441/files#diff-10543dd166a0b72920e0f056f4501376749c568554db0209dbd2cc8535025973L130))
- PJM_TOKEN (stopped being used [here](https://github.com/electricitymaps/electricitymaps-contrib/pull/4871/files#diff-40a3ce6e7bcbd2976197b77c0d82bf8cfd6335230a68ae48e37ca0ad6321189bL141))