## Vision

* User Interface (GUI): Develop an intuitive and visually appealing interface to replace the current Node-RED setup.
* Middleware Integration: Enable seamless coupling with platforms like Home Assistant or similar solutions to simplify device connections and management.
* Ready-to-Use Images: Offer pre-configured Docker images and long-term solutions with pre-installed hardware for easy deployment.
* Device Anbindung (Integration): Standardize and expand support for various devices and protocols to ensure scalability and flexibility.

## Roadmap

### Milestone 1.0.0

* Stable /v1 API (backwards compatibility for future changes, or bump to /vN)

### Milestone 0.1.0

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
* PDF shows actual dates/time (x-axis)
* PDF from old run still accessible (maybe optimize returns id and that id can be taken for pdf endpoint or latest without id, last n ids or last n days are preserved)
* translate endpoints
* Tests:
  * all endpoint are tested for deployed server (docker-compose)
* Documented Workflow for HA(/OpenHab) integration + evcc
  * HA/OpenHab interface (e.g. MQTT)
* Documentation about general system usage on README (not for development, forward to contributing.md)
  * hardware requirements (pi)
  * platforms specifics? (linux/windows/mac)
  * setup guide with python package
  * setup guide with docker image
* Swagger API-docs with examples, more detailed
* Release process
  * PyPi Packaging
  * Dockerhub image
  * Publish documentation on ReadTheDocs
* MR workflow required? (approvals who, how many, when to use feature branch, when to use main)
* User management (access control, e.g. config change, prediction update, read-only etc.)
  * Database
* GUI
  * Dashboard
  * Update predictions
  * Update optimization
  * Update config
  * Mobile support
* Middleware (take inspiration from evcc)
  * MQTT
  * HA-Addon
  * OpenHab-Addon
* Extendable interface (documentation how to add new device with its own mutation/optimization into system)
* Support for multiple devices
  * pv/inverter
  * ev
  * batteries
  * household devices
* All components optional (where applicable)
* Review contributions guide for new developers (where to start, setup, how to test, PR process)
* Systems runs out-of-the-box without config changes (maybe in GUI setup wizard)
* stochastic optimization (encounter variance) 