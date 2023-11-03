# Manual capacity update 

This page contains guidelines to manually update the capacities of the following zones. You can find more information about the process [here](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Capacity-update-process).
* [AU-NT](#au-nt)
* [CA-SK](#ca-sk)
* [CH](#ch)
* [DK-BHM](dk-bhm)
* [FO](#fo)
* [FR-COR](#fr-cor)
* GT <a name="#gt"></a>
* HN <a name="#hn"></a>
* IN <a name="#in"></a>
* KR <a name="#kr"></a>
* PH <a name="#ph"></a>
* RU <a name="#ru"></a>
* SE <a name="#se"></a>
* TW <a name="#tw"></a>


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

## CH <a name="#ch"></a>
**Main link**: https://www.uvek-gis.admin.ch/BFE/storymaps/EE_Elektrizitaetsproduktionsanlagen/

Capacity is available in a table on the webpage.

## DK-BHM <a name="#dk-bhm"></a>
**Main link**: https://reempowered-h2020.com/pilots/bornholm/

> **Note**: This source may not be updated in the future. Fossil capacity should not change or be mothballed but wind and solar capacity are likely to increase.

## FO <a name="#fo"></a>
**Main link**: https://www.sev.fo/english/the-power-supply-system

Consider Thermal to be **oil** generation.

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

<table>
  <thead>
    <tr>
      <th>Mode</th>
      <th>Electricity Maps mode</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Hidroeléctrica</td>
      <td>hydro</td>
    </tr>
    <tr>
      <td>Hidroeléctrica GDR</td>
      <td>hydro </td>
    </tr>
    <tr>
      <td>Geotérmica</td>
      <td>geothermal </td>
    </tr>
    <tr>
      <td>Solar Fotovoltaica</td>
      <td>solar </td>
    </tr>
    <tr>
      <td>GDR Fotovoltaica</td>
      <td>solar </td>
    </tr>
    <tr>
      <td>Eólica</td>
      <td>wind </td>
    </tr>
    <tr>
      <td>Turbinas de Vapor</td>
      <td>gas </td>
    </tr>
    <tr>
      <td>Turbinas de Gas</td>
      <td>gas </td>
    </tr>
    <tr>
      <td>Turb. de Gas Natural</td>
      <td>gas </td>
    </tr>
    <tr>
      <td>Motores de CI</td>
      <td>oil </td>
    </tr>
    <tr>
      <td>Ing. Azucareros</td>
      <td>biomass </td>
    </tr>
    <tr>
      <td>GDR Térmico</td>
      <td>unknown </td>
    </tr>
  </tbody>
</table>

> **Note** GDR corresponds to the distributed generation capacity

## HN <a name="#hn"></a>
**Main link**: https://siehonduras.olade.org/WebForms/Reportes/VisorDocumentos.aspx?or=453&ss=7&v=1

**Search for**: Informe Estadístico Anual del Subsector Eléctrico

**Data table**: Tabla 1 – Potencia eléctrica instalada

**Mode mapping**:

<table>
  <thead>
    <tr>
      <th>Mode</th>
      <th>Electricity Maps mode</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FÓSIL</td>
      <td>oil</td>
    </tr>
    <tr>
      <td>HIDROELÉCTRICA</td>
      <td>hydro </td>
    </tr>
    <tr>
      <td>SOLAR</td>
      <td>solar </td>
    </tr>
    <tr>
      <td>EÓLICAS</td>
      <td>wind </td>
    </tr>
    <tr>
      <td>BIOMASA</td>
      <td>biomass </td>
    </tr>
    <tr>
      <td>CARBÓN</td>
      <td>coal </td>
    </tr>
    <tr>
      <td>GEOTÉRMICA</td>
      <td>geothermal </td>
    </tr>
  </tbody>
</table>

## IN <a name="#in"></a>
