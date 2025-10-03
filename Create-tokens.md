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

Follow the instructions at https://www.esios.ree.es/en/page/api

As of December 2024, they say you should email consultasios@ree.es without further details. You could, for example write a title like `Request for a personal API token` and a body of:

```
Hello, could I be provided a personal API token?

I'm looking to contribute to an open-source project that makes use of your API (https://app.electricitymaps.com/), where having a personal API token would be relevant.

Best regards
<sign here>
```

## EIA_KEY

Follow the instructions at https://github.com/systemcatch/eiapy#setting-up-your-api-key

## FINGRID_TOKEN

Follow the instructions at https://data.fingrid.fi/en/instructions

## NED_TOKEN

Register at https://ned.nl/nl and confirm your email, then log in and visit a page titled API and generate a key.

## TR_USERNAME and TR_PASSWORD

Register at https://giris.epias.com.tr and confirm your email. The email is the username.

## EMAPS_NORDPOOL_USERNAME and EMAPS_NORDPOOL_PASSWORD

This API requires you to be signed up as a paying customer, and this documentation should be updated to reflect when and how development effort will need this.

## OPENELECTRICITY_TOKEN

Register at https://platform.openelectricity.org.au/ - You should be able to generate an API key with a set duration once registered.

## Environment variables no longer used

This is a list of previously used environment variables that are no longer used.

- ENTSOE_REFETCH_TOKEN (stopped being used [here](https://github.com/electricitymaps/electricitymaps-contrib/pull/6312/files#diff-3f4424ecd90d00a01ca118800343e91f068c9a7ead74f236ef75a82f23e9dbb9L490))
- ELEXON_TOKEN (stopped being used [here](https://github.com/electricitymaps/electricitymaps-contrib/pull/6441/files#diff-10543dd166a0b72920e0f056f4501376749c568554db0209dbd2cc8535025973L130))
- PJM_TOKEN (stopped being used [here](https://github.com/electricitymaps/electricitymaps-contrib/pull/4871/files#diff-40a3ce6e7bcbd2976197b77c0d82bf8cfd6335230a68ae48e37ca0ad6321189bL141))