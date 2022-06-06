# Guiding principles for decision making.
Hierarchical (ordered) lists for determining feature inclusion. 
“Nice to have” features must not compromise essential features. 
Excluded features will not influence design.


> Key:
> - Principle (ordered)
>   - Example features


## Essential (must have):
- Support core features even while offline
  - Flight instruments (speed / alt)
  - Way-Point Navigation
  - Map tiles
- Flight planning (waypoint setup)
  - In flight editing
  - In field editing
- Face-to-screen time minimized (avoiding task saturation)
  - Coalesce essential flight information into one UX (no multiple apps)
  - UI optimized for in-flight use cases
- Coordinate group XC flights
  - Communications
  - Flight plan sharing
  - Shared live locations


## Extra (nice to have):
- Additional sources of in-flight info
  - ADBS - viewing
  - ADBS - proximity warnings
  - Weather - info
  - Weather - warnings
  - Airspaces
  - Notams
- In-flight analysis
  - Live adjusting fuel burn prediction
  - Glide/range calculations
- Post-flight analysis
  - Flight path tools / visualizations
  - Fuel statistics


## Excluded (will not have):
- "Life saving device". Not meant to replace Garmin inReach
- Support devices other than Android / iOS
- Social media features
- Retain sensitive personal data
