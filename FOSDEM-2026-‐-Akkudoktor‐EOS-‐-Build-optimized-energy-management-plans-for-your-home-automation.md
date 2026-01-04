# Abstract

[Akkudoktor-EOS](https://github.com/Akkudoktor-EOS/EOS) (Energy Optimization System) is an open-source platform designed to generate highly optimized energy management plans for home energy management systems. Initially developed by Dr. Andreas Schmitz ([“Akkudoktor”](https://www.youtube.com/@Akkudoktor)), EOS has been publicly available for just over a year and has already built a community of users who integrate it into their home automation environments.

At its core, EOS is a self-hosted server that calculates optimal schedules for batteries, electric vehicles, and household devices. These plans are derived from user configuration, real measurement data, and automatically retrieved or self-generated forecasts. EOS focuses on long-term optimization over a day or longer. The home automation system manages short-term control. Together, they combine strategic planning with real-time execution, delivering the best of both worlds in home energy management.

Common applications include optimizing consumption under dynamic electricity tariffs, ensuring cost-efficient EV charging, shifting flexible loads to cheaper periods, and connecting seamlessly with systems such as Home Assistant or NodeRED.

EOS stands out through its genetic algorithm, enabling optimization of any behavior that can be simulated—without the limitations of linear or convex models. Non-linear battery degradation, grid-stress signals, comfort models, or heat pumps with non-linear COP fields can be used directly, without artificial simplification. This makes EOS highly modular and flexible, allowing new components or physical models to be added and immediately included in the optimization.

# Talk

## What is EOS (history and basics)

* Idea by **Andreas Schmitz** https://www.youtube.com/watch?v=sHtv0JCxAYk
* Quite young (public for about 1.5 years)
* Simple basics:

  * A self-hosted server that provides optimized **Energy Management Plans** at regular intervals
  * based on configuration done by the user
  * based on measurement data provided by the user
  * based on forecasts automatically generated or retrieved by EOS

### Notes and supporting content
---

## What Users Do with EOS (User Stories)

* **Problem space**

  * Dynamic electricity tariffs
  * Charging the car on time and at low cost
  * Shifting consumption to cheap periods
  * Integration with home energy management systems
  * ...?

* **Andreas**

  * Better results with dynamic tariffs than with EEG feed-in
  * Protecting the battery??
  * Ensuring the car is charged in time??
  * Can this be integrated into everyday family life??

* **Alexander**

  * House self-sufficiency with dynamic tariffs
    * Automatic battery charing of three individual batteries
    * Charging from the grid at the optimal time
    * Highest possible self-sufficiency with the lowest possible grid costs
  * Hot Water
    * Surplus heating of hot water, reducing cost of "Fernwärme"
  * EV Charging
    * Surplus charging
    * Battery booster charging
    * Lowest cost grid charging
  * Using Home Appliances at the optimal time
    * Notification vs. hard switching
    * Planning e.g. 3x Washing Machine + 3x Tumble Dryer at the same day

* **Markus**
> My home has a wood pellets based burner with a 700l buffer and a 4.5 kW three phase heating rod, a 9.3 kW (peak) PV system with a DC connected 10.2 kWh net capacity battery and two EV's. I'm using Home Assistant to control the battery discharge, the three phases of the heating rod and my wallbox.
During the summer months (March till October) the PV system uusally provides enough power for the whole house, so that only a small amount of electricity is needed from the grid and the wood pellets burner can be kept powered off. For the rest of the months the EOS system helps in reducing the grid costs by shifting the power usage to the time when the electricity price is low. I'm using atm. Tibber as an electricity provider as i can use their Pulse Bridge to get dynamic prices while I'm still waiting on my Smart Meter Gateway.
One Home Assistant automation called every 30 seconds handles the distribution of the surplus energy to the heating rod and the wallbox. The rest of the energy goes into the battery. The phases of the heating rod can be controlled via three individual Shelly 1 PM and the (go-e) wallbox can be controlled via MQTT between 6 and 16A with a single or three phases. 
The surplus energy is calculated by using the consumption from the electricity meter of the PV system and subtracting the consumption of the two devices to control (heating rod, wallbox). This value is then filtered to smooth it and passed into the automation, which decides according to the temperatures in the buffer, the SOC of the potentially connected EV and the SOC of the PV battery, where the power should be distributed to (e.g. the PV battery should not reach 100% already in the morning, but as late as possible).
Another automation optimizes grid costs via the EOS system is called every 30 min. It uses the energy prices from the Tibber and the EPEX spot integration, the electricity consumption from the same weekday day last week and the PV forecast from the Open-Meteo Solar Forecast integration. The optimization result is then used to control discharging the PV battery and charging a potentially connected EV from the grid to its target SOC. As the optimization is always running until midnight of the next day, the plan always tries to reach the target SOC until that time at the latest.
All these automations can be overridden manually via Home Assistant helper entities if there is a more urgent need.  
<img width="1000" height="500" alt="Forecast 2026-01-03 213339_Elroq" src="https://github.com/user-attachments/assets/7442c15a-17a8-439d-936e-54a0a19b5af1" />

  * House self-sufficiency with dynamic tariffs
    * Control battery discharge
    * Charging the DC coupled battery from the grid is not possible due to the used inverter
    * Lowest possible grid costs
  * Hot Water
    * Surplus heating of hot water, reducing usage and theerefore CO2 prodction
  * EV Charging
    * Surplus charging
    * Lowest cost grid charging


### Notes and supporting content

---

## What's Special

* **Genetic Algorithm**

  * Short explanation and the benefits (all what can be simulated can be part of the optimization, no articial symplification as is needed for linear models and also AI)
  * Why not AI — or where AI *might* play a role

* **Own forecasts** with adaptation to real conditions (load)

* **Interoperability and adapters** for Home Assistant, Node-RED, EVCC??

  * very simple
  * Very short **live demo** of a first-time run (initial setup example) using EOSdash dashboard??

* **S2 Instructions** for resource control


### Notes and supporting content
---

## What May Come

* Multi-purpose optimization (price + revenue + CO₂ + wear)
* Battery-friendly charging and discharging (goal: maintain ~50% state of charge over long periods)??


### Notes and supporting content
---

## Get Involved

* GitHub
* ReadTheDocs
* DockerHub
* Akkudoktor.net


### Notes and supporting content
---

**Q&A:**