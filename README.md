# LAST STOP: Highway Logistics
## Prototype v0.1

A playable Three.js vertical slice set at a roadside fuel station in Texas. Built for mobile first, with hybrid touch + keyboard/mouse controls.

### Run locally
Because this project uses ES modules, serve the folder over HTTP (do not open index.html as file://):
- Python: `python -m http.server 8000`
- Then open http://localhost:8000

### v0.1 features
- 3D roadside station, canopy, highway and Texas-style roadside scenery.
- Isometric overview and first-person camera toggle.
- Touch joystick and swipe camera controls on mobile; WASD and mouse on desktop.
- Starting balance and reputation.
- Up to eight pump slots; buy additional pumps.
- Order АИ-92, АИ-95 or diesel in different quantities.
- Tanker delivery and manual fuel transfer into the pump.
- Customer vehicle arrival and manual service loop.
- Basic money, reputation and customer counters.

### Prototype limitations
This is a first playable slice, not a finished economy simulation. The first pump handles the service loop; later versions can add individual fuel types per pump, store, employees, traffic simulation, save data and balancing.
