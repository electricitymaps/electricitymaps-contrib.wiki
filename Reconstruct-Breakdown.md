> [!WARNING]  
> The Reconstruct Breakdown model is no longer in use

## Model overview

The _Reconstruct Breakdown_ model is used when the total production of a zone is available in real-time, but its breakdown is unknown or insufficient.

Some types of production modes are highly variable. For example, variable renewables vary due to weather: wind production depends on wind speed, and solar production depends on the amount of sunlight available. We construct a model for each of these production modes, that we trained on historical data.
Once these production values have been estimated, the rest of the production is estimated by applying a static breakdown over the remaining production (total - variable renewables).


### Detailed description

The diagram below details the inner workings of the Reconstruct Breakdown model.

![ReconstructBreakdown](https://user-images.githubusercontent.com/32778266/154636812-cbab3908-f6aa-4e06-a47e-3f191a0ca1ba.png)
<p align="center">
    Figure 1: Schematic view of the Reconstruct Breakdown
</p>

The data required to run the model encompasses both real-time:
- total production
- weather features

And historical aggregates:
- historical production mix

