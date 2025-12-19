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