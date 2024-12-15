## Vision

* User Interface (GUI): Develop an intuitive and visually appealing interface to replace the current Node-RED setup.
* Middleware Integration: Enable seamless coupling with platforms like Home Assistant or similar solutions to simplify device connections and management.
* Ready-to-Use Images: Offer pre-configured Docker images and long-term solutions with pre-installed hardware for easy deployment.
* Device Anbindung (Integration): Standardize and expand support for various devices and protocols to ensure scalability and flexibility.

## Roadmap

### Milestone 1.0.0

tbd

#### Config change TODOs

* refactor ems into new class layout
* optimize doesn't change global config state
* load balancer fasthtml/fastapi
* tests don't affect dev/user config
* hardcoded pvforecast attributes
* mypy works with pre-commit but still has a few issues on venv execution
* float <-> int changes of individual
* missing API documentation of all the new pydantic models (description fields), documentation/examples about usage

Questions:
* nested config for convenience (imho better readability)?


#### To-Do's unsorted
* translate German code to English
1. inverter
2. battery
3. ems
4. devices

* improve optimization by reducing generations needed
* fix pdf generation, parts of graphs do intersect
* translate endpoints