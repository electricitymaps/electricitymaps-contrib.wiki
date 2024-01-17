This page contains guidelines to manually update the capacities of the following zones. You can find more information about the process [here](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Capacity-update-process).
* [AU-NT](#au-nt-)
* [CA-SK](#ca-sk-)
* [CA-QC](#ca-qc-)
* [CH](#ch-)
* [DK-BHM](#dk-bhm-)
* [FO](#fo-)
* [FR-COR](#fr-cor-)
* [FR](#fr-)
* [GT](#gt-) 
* [HN](#hn-)
* [IN](#in-)
* [KR](#kr-) 
* [PH](#ph-)
* [PL](#pl-)
* [RU](#ru-)
* [SE](#se-)
* [TW](#tw-)


## AU-NT <a name="#au-nt"></a>

For AU-NT, Capacity data is available from two different sources.

For conventional power generation:

- **Main link**: https://territorygeneration.com.au/about-us/our-power-stations/

Solar capacity is available on **OPENNEM**, this data can be collected using the OPENNEM parser by doing the following:

- Run `poetry run capacity_parser --zone AU-NT --target_datetime 2023-01-01` 
- Update other capacity manually using the same format
  
## CA-SK <a name="#ca-sk"></a>
  **Main link**: https://www.saskpower.com/Our-Power-Future/Our-Electricity/Electrical-System/System-Map

Capacity data is available in a html table and can be parsed. A parser was not built as we only collect daily data for this parser.

## CA-QC <a name="#ca-qc"></a>
  **Main link**: https://www.hydroquebec.com/generation/generating-stations.html

The capacity is available in 3 different tables and needs to be aggregated. 
The Churchill generation station are hydro power plants. 

> **Note**: A parser was not developed for this zone as it is not currently one of our priority zones.


## CH <a name="#ch"></a>
**Main link**: https://www.uvek-gis.admin.ch/BFE/storymaps/EE_Elektrizitaetsproduktionsanlagen/

Capacity is available in a table on the webpage.

## DK-BHM <a name="#dk-bhm"></a>
**Main link**: https://reempowered-h2020.com/pilots/bornholm/

> **Note**: This source may not be updated in the future. Fossil capacity should not change or be mothballed but wind and solar capacity are likely to increase.

## FO <a name="#fo"></a>
**Main link**: https://www.sev.fo/english/the-power-supply-system

Consider Thermal to be **oil** generation.

## FR <a name="#fr"></a>
> **Note**: This is only for battery storage capacity

**Main link**: https://analysesetdonnees.rte-france.com/flexibilites/stockage 

**Data Chart**: Puissance installée des batteries

> Disclaimer: We have not found a source that enables us to collect all capacity for FR yet. We hope to change this in the future

## FR-COR <a name="#fr-cor"></a> 
**Main link**: https://corse.edf.fr/edf-en-corse/nos-installations-en-corse/nos-moyens-de-production-electrique-en-corse

See data in the section _“La carte au format texte”_

> **Note**: This source may not be updated in the future. Fossil capacity should not change or be mothballed but wind and solar capacity are likely to increase.

## GT <a name="#gt"></a> 
**Main link**: https://ager.org.gt/wp-content/uploads/

**Guidelines**:

- Navigate the repo to the selected year.
- In the latest months, find the report named `9.-monitor-mensual-mercado-electrico-guatemalteco`
- The data is available in the last section of the report **CAPACIDAD INSTALADA EN EL S.N.I. [POTENCIA EFECTIVA]**

**Mode mapping**:
|         Mode         | Electricity Maps mode |
|:--------------------:|:---------------------:|
| Hidroeléctrica       | hydro                 |
| Hidroeléctrica GDR   | hydro                 |
| Geotérmica           | geothermal            |
| Solar Fotovoltaica   | solar                 |
| GDR Fotovoltaica     | solar                 |
| Eólica               | wind                  |
| Turbinas de Vapor    | gas                   |
| Turbinas de Gas      | gas                   |
| Turb. de Gas Natural | gas                   |
| Motores de CI        | oil                   |
| Ing. Azucareros      | biomass               |
| GDR Térmico          | unknown               |


> **Note** GDR corresponds to the distributed generation capacity

## HN <a name="#hn"></a>
**Main link**: https://siehonduras.olade.org/WebForms/Reportes/VisorDocumentos.aspx?or=453&ss=7&v=1

**Search for**: Informe Estadístico Anual del Subsector Eléctrico

**Data table**: Tabla 1 – Potencia eléctrica instalada

**Mode mapping**:
|      Mode      | Electricity Maps mode |
|:--------------:|:---------------------:|
| FÓSIL          | oil                   |
| HIDROELÉCTRICA | hydro                 |
| SOLAR          | solar                 |
| EÓLICAS        | wind                  |
| BIOMASA        | biomass               |
| CARBÓN         | coal                  |
| GEOTÉRMICA     | geothermal            |

## IN <a name="#in"></a>

Capacity is collected from two main sources. Both sources are pdf and revised at least twice a year.

For renewable sources, data is published by the Ministry of New and Renewable Energy

- **Main link**: https://mnre.gov.in/en/physical-progress/
- **Report name**: State-wise RE installed capacity

The data is available at the state level and should be aggregated as follows:

- Northern grid: Delhi, Haryana, Himachal Pradesh, Jammu and Kashmir, Ladakh, Punjab, Rajasthan, Uttar Pradesh, Uttarakhand
- Western grid: Maharashtra, Gujarat, Madhya Pradesh, Chhattisgarh, Goa, Dadra and Nagar Haveli
- Southern grid: Tamil Nadu, Karnataka, Kerala, Andhra Pradesh, Telangana, Pondicherry
- Eastern grid: Bihar, Jharkhand, Odisha, West Bengal, Sikkim
- North-Eastern grid: Arunachal Pradesh, Assam, Manipur, Meghalaya, Mizoram, Nagaland, Tripura

> **Note**:
> This report only includes small hydro. Conventional hydro is published on the National Power Portal. Total hydro capacity is the sum of both.

For conventional power generation, data is published by the National Power Portal.

- **Main link**: https://npp.gov.in/publishedReports
- **Report name**: All India Installed Capacity of Power Stations (available in pdf and xls)

## KR <a name="#kr"></a>

 > **Note**: Ember does not publish hydro storage capacity. The rest of the data is collected from EMBER. The value for pumped storage should be extracted and added manually to the capacity configuration.
**Main link**:https://www.khnp.co.kr/eng/contents.do?key=414

## PH <a name="#ph"></a>
**Main link**: https://doe.gov.ph/electric-power

> _Disclaimer_: the website is geo-blocked and can only be accessed by using a VPN.

**Report name**: YYYY List of Existing Power Plants in Grid areas for Luzon, Visayas and Mindanao

The report is published every six months and is available in pdf format. The report includes capacity data for all sub-zones for production and battery storage.


## PL  <a name="#pl"></a>

The capacity allocated as "Other" on ENTSOE is battery storage. This amount should be reallocated as battery storage

**Main link**: https://energy.instrat.pl/en/electrical-system/generation-capacity-are/

## RU  <a name="#ru"></a>

**Main link**: https://minenergo.gov.ru/node/532

> _Disclaimer_: the website is geo-blocked and can only be accessed by using a VPN

**Table name**: Table 3 Structure of installed capacity of power plants [...]

> **Note**:
> Data has not been updated since 01-01-2020, it would be good to see if an other source exists.

## SE <a name="#se"></a>

**Main link**: https://www.svk.se/om-oss/rapporter-och-remissvar/

**Report name**: Kraftbalansen på den svenska elmarknaden, rapport YYYY

The report is published annually and in pdf format.It should be updated at the end of May of the following year.

**Table name**: Tabell 3. Installerad effekt [MW] per kraftslag

**Table name**: Pumped-Storage Power Plants

## TW <a name="#tw"></a>

> **Note**: Ember does not publish hydro storage capacity. The rest of the data is collected from EMBER. The value for pumped storage should be extracted and added manually to the capacity configuration.

**Main link**: https://www.taipower.com.tw/en/news_noclassify_info.aspx?id=4190&chk=a6afa390-3b52-42eb-bc94-db2afc6cdb6c&mid=4440&param=pn%3d1%26mid%3d4440%26key%3d

**Mode name**: P.S. hydro
