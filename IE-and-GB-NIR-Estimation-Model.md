# Model Overview
***
The data fetched from EIRGRID Group is incomplete. The parser collects data for the following kinds:
* Demand,
* Wind production, 
* Solar production,
* Electricity exchanges. 

Generation data published by EIRGRID does not provide a full production breakdown. 

Consequently, production for Ireland and Northern Ireland is estimated using the Mode Breakdown model. The estimation process is as follows:

1. The parser collects wind production and unknown production. Unknown production is estimated as:
> _Demand + net exports - wind - solar
2. Unknown production is then broken down using data from SEAI or BRMS.
    *  In the case of Ireland, unknown production is reallocated using a monthly production mix. This monthly mix is computed for the last three full years of data. This enables the capture of the different modes' seasonality. 
    *  For Northern Ireland, unknown production is broken down using an annual production mix. 

<img width="600" alt="Screenshot 2023-02-08 at 15 43 15" src="https://user-images.githubusercontent.com/107848894/217563002-05fb3242-0129-48cb-bd8d-78cd4e032729.png">

**Figure 1:** Monthly production mix to reallocate for Ireland

<img width="600" alt="Screenshot 2023-02-08 at 15 44 02" src="https://user-images.githubusercontent.com/107848894/217562952-86475125-ebe2-47bb-b3d6-b59aecf9277c.png">

**Figure 2:** Annual production mix to reallocate for Northern Ireland