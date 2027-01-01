## Panoramic Drive GPS handoff
- Opening Panoramic Drive starts high-accuracy browser GPS if no fresh reliable fix is available. A temporary map-center or selected-destination Street View request is shown while GPS loads.
- When a valid fix arrives, the panorama request automatically moves to the phone's current coordinates. The My GPS location control can request a refresh at any time.
- GPS acquisition still depends on HTTPS, user permission, device settings, signal quality and browser availability.

## Screen-awake driving display
- The header includes an optional **Screen awake: ON/OFF** control. When enabled, the browser Screen Wake Lock API requests that the display remain awake while the app is visible.
- The lock is released when the page is hidden and requested again when it becomes visible. Browser/iOS support, Low Power Mode, battery state, and system policy can still prevent or release the lock; it is not a guarantee against screen dimming.
- The control is off by default and does not change iPhone Auto-Lock settings.

## GPS reading freshness safeguards
- The app ignores GPS readings with missing/invalid timestamps, readings more than 5 seconds in the future, readings older than 30 seconds, and readings older than the last accepted fix. This prevents an expired or out-of-order browser location callback from moving the car marker or overwriting a newer position.
- Ignored readings do not update route progress, speed-limit checks, traffic checks, or voice guidance. The app waits for a newer phone GPS fix when no usable fix remains.

## Route progress distance units
- Live route progress labels now explicitly show miles travelled and miles remaining, matching the app's mile-based distance formatting.

# Panoramic Drive AI Pro Max

## Free preview
https://1wb1965197116-jpg.github.io/Panoramic-Drive-AI-Pro-Max/

## Publish with GitHub Pages
Repository Settings → Pages → Deploy from a branch → branch `main` → folder `/(root)` → Save.

## TomTom API diagnostics
- The **Test TomTom Traffic Flow key** button checks road-speed access at a current GPS or route point.
- The **Test TomTom Routing API** button sends a traffic-aware route request for the current planned route and reports whether Routing API access works. It does not replace or change the active route.
- The **Check accidents, closures & disabled vehicles** control tests the separate Traffic Incidents API while checking the route. A successful response with no matching incidents does not prove the road is clear.
- Each TomTom product is tested independently; success for Traffic Flow does not guarantee Routing or Traffic Incidents access.

## API key manager
- A dedicated **API Keys** shortcut beside the main menu opens the sidebar and scrolls directly to the API Key Manager.
- The manager stores up to 10 provider key entries locally on this browser/device; it is not a secure vault and does not synchronize across devices.
- TomTom keys can be connected to the existing traffic features. Other provider keys remain saved for future integrations until those integrations are implemented.

## Included
- Responsive mobile-first driving dashboard
- Browser GPS tracking (requires HTTPS and location permission), with a live location marker and reported accuracy
- GPS follow mode toggle, one-tap recenter control and device-compass heading indicator (device/browser support and permission required)
- Full-screen interactive OpenStreetMap map on the main screen, with destination search overlay
- Separate 3-D driving map using the OpenFreeMap Liberty vector style, with 3-D building extrusions where mapped building-height data is available
- Separate 2-D OpenStreetMap view remains available; switch between 2-D and 3-D without losing the planned route
- Adjustable 3-D camera pitch (40°, 50° and 60°), GPS-following vehicle marker and route overlay
- Road-ahead camera framing: in GPS follow mode, shifts the vehicle toward the lower part of the screen to show more road ahead; can be switched off with the Road ahead control
- Optional 3-D ground elevation and subtle hillshade using public AWS Terrain Tiles (Terrarium format), with an on-screen terrain on/off control
- Smoothly interpolated GPS vehicle-marker movement between phone location updates, with a closer road-follow camera when GPS follow is enabled
- Main map displays the calculated driving route, current GPS marker, destination and numbered stop markers
- Driving route preview with distance and estimated duration
- Up to 3 intermediate stops, with reorder and remove controls
- Route corridor suggestions for fuel, restaurants/cafes, hotels, hospitals/clinics and EV charging
- Suggested stops are inserted in approximate driving order along the calculated route; manual reorder and remove remain available
- Stop cards show available mapped address, phone tap-to-call, opening-hours, cuisine, map and website details when OpenStreetMap contains them
- Save up to 30 trips and reload destinations with up to 3 stops
- Save favorite destinations and set them as a trip destination
- Parked-car location capture using current GPS, with walking/driving directions and delete/update controls
- Recent destination history (up to 10) with quick selection, individual removal and clear-history control
- Calculated route history (up to 20) with saved stops, estimated distance/time, reload and delete controls
- Trip organizer with custom folder names and purpose tags (Personal, Work, Family, Vacation, Business, Road trip or Other)
- Saved trips and calculated routes are visually grouped by folder; one-tap reopen restores the route and recalculates it when GPS is available
- Saved trips, favorites, parked-car location, recent destinations and route history use browser local storage on the current device; they are not account-synced or cloud-backed
- Google Maps driving-route handoff
- Panorama-style illustrative demo view
- Map-first layout with navigation, trip planning and saved tools organized in a slide-out sidebar
- Quick nearby searches for gas, food, hospitals and parking
- PWA manifest and service worker caching the app shell

## Free public services and limitations
- Geocoding uses the public Nominatim service.
- Road routing uses the public OSRM demo service.
- Route stop discovery uses the public Overpass API and OpenStreetMap data. Results are filtered to places within roughly 1.8 km of the route corridor; data may be incomplete and public services can be rate-limited or unavailable.
- The 3-D view loads OpenFreeMap Liberty vector tiles and building data over the internet; coverage and building heights depend on OpenStreetMap data. It is not photorealistic 3-D, and map tiles are not included in the app-shell offline cache.
- Distance-to-route matching is approximate. Confirm every suggested place and its access before traveling.
- The cached app shell does not cache third-party map tiles, route data or place-search results and does not provide offline navigation.

## Not yet integrated
- Real 360° street-level imagery
- GPS-synchronised panorama playback
- AI assistant backend
- Turn-by-turn voice navigation
- Offline map tiles or offline street imagery
- Live traffic or live camera feed

Real imagery and AI integrations may require provider accounts, API keys, usage limits or paid services. No paid API is required for the current preview.

## Safety
Do not operate or interact with the app while driving. Set destinations and permissions while parked.


## Interface layout
- Full-screen OpenStreetMap view occupies the main screen.
- Destination search is a floating input window over the map.
- GPS, route planning, intermediate stops, route discovery, trip folders, saved trips, favorites, parked-car location, recent destinations, route history, quick places, and system status are contained in a slide-out sidebar.
- Open the sidebar with the menu icon; close it with the close icon, by tapping the shaded area, or by pressing Escape.


## Voice search and spoken route guidance
- A microphone button beside the main destination search uses the browser Speech Recognition API when available; recognized words are sent to the existing OpenStreetMap place search.
- Route requests ask OSRM for maneuver steps. The sidebar includes spoken-guidance on/off and repeat-next-instruction controls using the browser Speech Synthesis API.
- Guidance advances using the device GPS position and approximate distance to each route maneuver. Browser support, microphone permission, GPS accuracy, connectivity, and the public routing service affect availability and reliability.
- This is a basic preview, not a safety-certified navigation system. It does not provide live traffic, lane guidance, guaranteed rerouting, or dependable background voice guidance. Use a dedicated navigation app for driving and do not operate the app while moving.


## Multi-destination selection and off-route recalculation
- Every search-result location now has one **Select this location** action. Selecting it always opens the map prompt with two clear choices: **Add another destination** or **Start trip**. The old one-tap Add stop action was removed so a location cannot bypass that decision.
- Adding another destination moves the current selection into the ordered intermediate-stop list and clears the search box for the next destination. Up to three intermediate stops are supported in this preview.
- During an active route, GPS fixes with reasonable reported accuracy are compared with the route line. Several consecutive fixes more than approximately 110 metres from the route trigger a recalculation from the current GPS position while retaining the configured stops and final destination.
- Automatic recalculation is throttled to avoid repeated public routing requests. It depends on GPS accuracy and the availability of the public OSRM routing service; it is not guaranteed turn detection or production-grade navigation.


## GPS accuracy and nearby search improvements
- The map now opens centered on the Jackson, New Jersey area until the phone supplies a live GPS fix.
- Place searches use the live GPS coordinates when available; otherwise they use the Jackson-area map center as a search-ranking reference. Results returned by OpenStreetMap are ranked by proximity to that reference, reducing unrelated distant chain-store matches.
- GPS requests use high accuracy and do not accept a cached location as the initial fix. The app displays the reported accuracy and draws an approximate accuracy circle around the GPS marker.
- The map only automatically follows a GPS fix when the browser reports accuracy of 100 metres or better. Weaker fixes remain visible but are labelled as weak; the app suggests moving near a window or outdoors.
- The displayed accuracy is the device/browser's estimate, not a guarantee of the phone's true position. The user must grant location permission and tap Start GPS or Locate me. Search ranking is a proximity preference, not a strict geographic boundary, so searches for distant destinations remain possible.


## GPS accuracy and diagnostics
- Starting GPS performs a fresh one-shot location request and starts a high-accuracy live watch; cached positions are not requested.
- Every GPS fix displays coordinates, reported horizontal accuracy, and approximate age. The app distinguishes strong fixes (30 m or better), usable fixes (100 m or better), and weak or stale fixes.
- Weak or stale fixes are not accepted as a route origin and do not move the map camera. The app waits for a fresh fix with reported accuracy of 100 m or better before calculating a route.
- The location marker and accuracy circle visualize the position and device-reported uncertainty. These are phone/browser estimates, not calibration performed by the app.
- On iPhone, verify Settings > Privacy & Security > Location Services is on, then Safari Websites location permission is set to While Using and Precise Location is enabled. For best results, test outdoors with the page open. iOS does not expose a software control that can recalibrate the phone's GPS receiver.


## 60-mile nearby place search
- The main search now accepts a place/business phrase, such as "ShopRite", and searches within a 60-mile radius of the search center.
- The optional "Near location or coordinates" field accepts a place/address or decimal latitude, longitude pair. If blank, the app uses a fresh usable GPS fix; otherwise it defaults to the Jackson, New Jersey area.
- Search results outside the 60-mile radius are removed and remaining results are sorted from nearest to farthest, with distance shown in miles.
- The search uses OpenStreetMap Nominatim and is subject to its coverage, result limits, availability and usage policy. It cannot guarantee every branch in the radius will be returned.


## Expanded nearby business search
- Business-name searches now query OpenStreetMap's Overpass database for mapped features with matching name or brand within 60 miles of the selected center.
- Results are deduplicated by coordinates, filtered to the exact 60-mile radius, sorted closest-to-farthest, and display their distance.
- If Overpass is unavailable, the app falls back to Nominatim address search, which returns fewer results. Public map data may be incomplete, and the service may throttle or time out on broad searches.


## Nearby business categories
- Main search includes category choices for grocery stores, gas stations, restaurants and cafes, hotels and motels, hospitals and clinics, pharmacies, EV chargers, parking, banks and ATMs, and hardware/home-improvement stores.
- Category searches query mapped OpenStreetMap features within 60 miles of the selected center, then deduplicate, filter and sort by straight-line distance. An optional name narrows category matches.
- Search results remain dependent on community map coverage and public Overpass service availability.

## 360-degree Street View during a route
- After a route is calculated and a reliable GPS fix is available, a 360° Street View shortcut appears on the main map.
- The shortcut opens Google Maps' panorama viewer at the phone's current coordinates. Google displays a panorama only where imagery coverage exists; it may choose the nearest available panorama rather than the exact GPS point.
- This free shortcut opens the panorama in Google Maps or the browser; it does not embed a live 360° viewer inside the app. An in-app Google Street View embed requires a Google Maps Embed API key. Google's Embed API currently requires a valid key, even though its requests are offered at no charge.


## In-app 360° Street View panel
- The 360° button now opens an in-app panorama panel over the map instead of immediately leaving the app.
- The panel attempts to load Google's Street View embed endpoint at the current GPS coordinates and includes an **Open in Google Maps** fallback.
- Google may block embedded viewing in some browsers or return no panorama when imagery is unavailable. If the iframe is blank or blocked, use the external Google Maps button. This is a best-effort public embed URL, not a guaranteed supported API integration.
- This does not provide continuous 360° imagery while driving; it opens a panorama at the phone's current position when the user taps the button. Do not interact with the panorama while driving.


## Route panorama checkpoints
- The in-app 360° panel now creates manual checkpoints along the calculated route, approximately every 5 km, with start/end points and a capped list for long routes.
- Selecting a checkpoint asks Google Maps for a panorama at that coordinate; the external Google Maps option uses the currently selected checkpoint.
- These are route-coordinate shortcuts, not verified Street View coverage locations. Google may show nearby imagery, no imagery, or block the embedded viewer. No API key or paid service was added.
- The app does not continuously move the panorama with the vehicle or automatically verify coverage along the route.


## GPS-driven panorama checkpoint selection
- While the in-app panorama panel is open, the optional Auto-select control can use reliable GPS fixes to advance to the next route checkpoint when the phone is within approximately 450 metres of it.
- Checkpoints are ordered along the calculated route and generated at roughly 5 km intervals. GPS matching uses nearest route geometry points and is an approximation.
- Auto-select can be switched off; manual checkpoint buttons remain available. Selecting a manual checkpoint moves the auto-follow sequence forward from that checkpoint.
- This feature only requests Google Street View at checkpoint coordinates. It does not verify imagery coverage, guarantee panorama loading, or provide continuous road video. Keep the phone stationary and do not operate the app while driving.

## GPS route progress dashboard
- Sidebar route-progress card displays GPS-matched progress percentage, travelled distance, remaining route distance, next waypoint and an estimated arrival time.
- Progress is projected onto the OSRM route geometry and updates when the browser receives usable GPS fixes. GPS accuracy and route geometry affect the estimate.
- Estimated arrival apportions the original OSRM route duration by remaining route distance. It excludes live traffic, waiting time and stop delays; it is not guaranteed navigation guidance.


## Route progress GPS confidence
- The route-progress panel also shows the shortest GPS distance from the planned route geometry.
- Positions more than 150 metres from the route are marked as approximate; positions more than 500 metres away show an off-route warning because the progress estimate may be misleading.
- This is a geometric comparison, not a traffic-aware or map-matched navigation engine. Follow road signs and use a dedicated navigation app for reliable turn-by-turn directions.


## Upcoming turn and next-stop distance
- The route-progress card shows the next planned stop and approximate remaining distance to it, plus the next OSRM maneuver instruction and distance to that maneuver.
- Maneuver and stop distances are projected onto the route geometry and update with usable GPS fixes. They may be approximate, particularly when GPS is inaccurate or the vehicle is off route.
- This is a preview aid, not dependable turn-by-turn navigation. Live traffic, lane guidance, stop dwell time and guaranteed voice guidance are not included.


## Automatic trip alerts and weather ahead
- The sidebar includes optional proximity alerts for upcoming route maneuvers and planned stops. On-screen alerts are enabled by default; spoken turn/stop alerts are a separate opt-in setting.
- Alerts are triggered from GPS-based route progress at approximate advance distances (turns: 500 m and 200 m; stops: 1 km and 300 m). They are one-time per stage for each calculated route.
- The weather-ahead panel samples up to four points along the remaining route and requests hourly temperature, precipitation probability, weather condition, wind and visibility from the free Open-Meteo forecast API. Forecast times are estimated from the original route duration and do not include traffic.
- Tap **Check weather ahead** to refresh. If weather voice broadcast is enabled, the app reads the sampled route forecast after a manual refresh. The weather panel also refreshes when a new route is calculated.
- Forecasts are point samples, not radar, live road-weather sensors, official warnings or guarantees. Open-Meteo availability, forecast coverage and network access affect results. Alerts and speech require the page to remain open with usable GPS; iOS background execution and audio behavior are not guaranteed.
- Weather and route alerts are informational only. Check official local weather alerts and never operate the phone while driving.


## Miles-first distance display and severe-weather cautions
- Route totals, progress, remaining distance, next-turn and next-stop distances, GPS distance from route, saved route history, route panorama checkpoint labels, weather sample distances and nearby route-place distances are displayed in miles. GPS sensor accuracy continues to show metres because that is the precision unit reported by the phone.
- Older saved route-history entries that contain kilometres are converted to miles when displayed; new entries store miles.
- Weather forecasts display Fahrenheit, wind in mph and visibility in miles. Forecast API requests explicitly request Fahrenheit and mph.
- Weather caution highlighting is reserved for forecast thunderstorms, snow, precipitation probability of 70% or higher, wind of 35 mph or higher, or visibility below one mile. These are app-generated forecast cautions, not official severe-weather alerts or road-condition reports.


## 3-D terrain elevation
- The 3-D MapLibre view requests Terrarium-encoded elevation tiles from the public AWS Terrain Tiles dataset (`elevation-tiles-prod`) and enables MapLibre's raster-DEM terrain rendering. A subtle hillshade layer can be switched with the **3-D Terrain: ON/OFF** control.
- The elevation source is public and does not require an AWS account or API key according to the AWS Open Data Registry. It is an internet dependency; tile availability, network access and the underlying elevation resolution vary by location. Terrain is not a road-surface model and must not be used to judge road grade, clearance, flood risk or driving safety.
- Terrain can be turned off without changing the 2-D Leaflet map, route, GPS marker or 3-D building style. The 3-D view remains dependent on OpenFreeMap vector tiles and the AWS elevation tile service.
- Attribution and dataset details: [AWS Open Data Registry — Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) and [Mapzen Terrain Tiles attribution/license](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).


## Road-ahead camera framing
- When GPS follow is active, the 3-D camera uses the device heading, maintains a close road-follow zoom and offsets the camera framing so the vehicle sits lower in the visible map area, revealing more of the route ahead.
- The **Road ahead: ON/OFF** control enables or disables this framing offset. Manually dragging or zooming the map pauses GPS follow; tap **Follow car** or the follow arrow to resume.
- Camera pitch choices are 40°, 50° and 60°, within the documented MapLibre camera pitch range. The phone's reported heading may be unavailable or noisy at low speeds, and GPS updates can lag; this is a camera-follow preview, not lane-level or road-center map matching.


## North Up / Direction Up orientation

The 3-D driving controls include an orientation toggle. Direction Up rotates the map to the vehicle's GPS/device heading while keeping the car symbol aligned with the screen. North Up keeps the map bearing at zero and rotates the car symbol to show its heading. The compass updates respect the selected mode. The 2-D Leaflet map remains north-up. Heading quality depends on the phone's GPS/device compass and may be unavailable or unstable at low speed; this is a map-orientation aid, not lane-level positioning.


## Automatic and manual day/night map themes

The 3-D map theme control cycles through Auto, Day, and Night. Auto follows the device's light/dark appearance preference; Day uses the OpenFreeMap Liberty style and Night uses the OpenFreeMap Dark style. Changing styles restores the app's terrain overlay and planned route after the new style loads. The 2-D Leaflet map retains its existing appearance. Both themes depend on OpenFreeMap's public style and tile service; network access is required, and provider availability or style details may change.


## Live GPS speedometer (mph)
- The main driving screen includes a compact speed display in miles per hour. It reads the browser/device GPS speed value (metres per second converted to mph) and lightly smooths updates to reduce display flicker.
- The speed is shown only when the GPS fix is fresh and reported accuracy is 100 metres or better. If the device does not provide a speed value, or the GPS fix is weak or stale, the display shows an unavailable/waiting state instead of inventing a speed.
- GPS speed is an estimate and may lag or fluctuate; compare with the vehicle's speedometer. This app is not a certified speedometer or speed-limit enforcement tool.


## Nearby mapped speed-limit display
- The main driving screen now checks OpenStreetMap road data near a fresh, usable GPS fix and displays the closest nearby road segment with a numeric `maxspeed` tag, converted to MPH. It refreshes after meaningful movement or a time interval and includes a manual refresh control.
- The road label and distance are shown so the displayed value is traceable to the nearest mapped segment. The app does not infer a speed limit from road type, and it shows no number when no nearby numeric limit is mapped.
- OpenStreetMap speed-limit coverage can be missing, outdated, or incomplete; the nearest mapped road may not be the road or direction the vehicle is travelling on. Conditional, temporary, lane-specific, school-zone, and direction-specific limits may not be fully represented. Always obey posted signs and local law. This feature is informational only, not a certified speed-limit recognition system.
- The lookup uses public Overpass endpoints and requires an internet connection; rate limits or outages can make the display unavailable.

## Optional overspeed warning
- The main-map speed-limit panel includes an **Overspeed alert: ON/OFF** control. When enabled, it displays a prominent on-screen warning if a fresh, usable GPS speed estimate exceeds the currently mapped nearby numeric speed limit by more than 5 mph.
- The warning is cleared when the alert is switched off, GPS becomes unreliable, the mapped limit is unavailable or stale, or the vehicle is no longer above the threshold. The limit lookup is based on nearby OpenStreetMap road geometry and can select a nearby parallel or crossing road; it is not guaranteed to be the road or direction being driven.
- The warning is visual only. It does not apply braking, change vehicle controls, or replace the vehicle speedometer, posted signs, or driver judgment. It is not a certified speed-monitoring or enforcement system. Keep the app open; browser GPS updates and public map-data availability affect behavior.

## Current road and upcoming turn road on the main map
- When a route is active, the floating driving HUD displays the current road name and the road name associated with the next route maneuver. If a route step includes a road reference, that reference is shown as well.
- These names come from OSRM route steps, which expose the mapped way name/reference and maneuver location. The next-turn distance is projected from the GPS-matched position onto the planned route geometry and is displayed in miles.
- The HUD identifies the next maneuver/road, not necessarily the formal name of the cross street. Some mapped roads have no name, and GPS drift, missing map data, rerouting, or travel off the planned route can make the displayed road or distance approximate. If the route service does not provide a name, the app shows an unavailable/turn instruction fallback rather than inventing a street name.
- This is route-preview guidance, not certified turn-by-turn navigation. Follow road signs and use a dedicated navigation system where dependable guidance is required.

## Mapped lane guidance and highway exit details
- The main driving HUD reads lane indications from the first intersection attached to the next OSRM route step. Each lane is drawn with its mapped arrow(s); lanes marked valid by the routing response are highlighted. The panel reports how many mapped lanes support the maneuver.
- When the route step includes exit labels or destination signage, the HUD displays the exit and/or “Toward” destinations, plus the road reference when present.
- Lane, exit and destination-sign metadata are optional in the public routing data and are often absent. The app explicitly shows when no lane or exit data is available; it never fabricates a lane recommendation or exit number.
- This information is advisory only. Roadworks, temporary signs, lane closures, GPS mismatch, and stale or incomplete map data may make it unsuitable for a maneuver. Follow posted signs and road markings; do not make abrupt lane changes based on the display.

## 3-D highway interchange preview
- While a route is active, the driving HUD scans upcoming route maneuvers for mapped on-ramps, off-ramps, merges, forks, and roundabouts within 5,000 metres (about 3.1 miles).
- The next matching maneuver is summarized with its route instruction, distance in miles, road name and road reference when available. A highlighted marker and label are placed at the maneuver location on the 3-D map.
- The preview marker is restored after a map style/theme change. It advances as GPS route progress changes.
- This is a route-step preview, not a live camera view of the interchange. It does not show every branching road or guarantee an exit number. It depends on routing data and usable GPS route matching; follow posted signs and do not rely on the marker alone.

## Automatic road-hazard and official weather-alert checks
- The sidebar includes a manual **Check road hazards ahead** action and an **Automatic hazard checks** toggle (enabled by default and saved locally). With a usable GPS fix and an active route, automatic checks are throttled to once every five minutes.
- The app queries the National Weather Service active-alert point endpoint for the current/next sampled route locations and displays alert event, severity, headline, expiration when supplied, and distance along the route. NWS documents point-based active alerts at `/alerts/active?point=latitude,longitude`. See the official [NWS Alerts API documentation](https://www.weather.gov/documentation/services-web-alerts).
- It also checks OpenStreetMap/Overpass for mapped road construction and access restrictions near the next sampled route point. This is community map data, not a verified real-time road-closure or crash feed.
- The Trip Planner also has a **Detour around traffic** action. It asks TomTom for traffic-aware driving alternatives (up to three) using the current route, current GPS position, and ordered intermediate stops. It offers a manual detour when the estimated remaining time is at least 60 seconds and 3% better than the current remaining-route estimate; the driver must tap **Use faster traffic-aware route** to apply it. The separate automatic reroute setting remains off by default and keeps its stricter three-minute / 10% threshold. This compares estimated travel times; it does not guarantee every incident is avoided, and the external navigation handoff may recalculate its own route.
- Spoken weather and hazard announcements use one shared priority queue with turn/stop guidance. Severe/extreme official weather hazards have the highest priority; they can interrupt a lower-priority announcement and clear lower-priority prompts waiting in the queue. Other road hazards and incident reports take precedence over ordinary turn prompts, while forecast summaries and routine turn/stop prompts have lower priority. Duplicate identical messages are suppressed for 90 seconds. Turning spoken guidance off clears the shared queue and cancels current speech. When **Speak weather forecasts and hazard warnings aloud** is enabled, route forecasts are checked automatically about every ten minutes while GPS and a route are active; the manual **Check weather ahead** action remains available. Browser speech restrictions, mute/focus settings, and iPhone background behavior can delay or suppress audio. This is an aid, not a substitute for watching the road or official warnings.
- The app also has an optional **TomTom-reported live incident** panel. With a TomTom key that has Traffic Incidents API access, it checks up to four small bounding boxes sampled along the remaining route, filters present reports, deduplicates incident IDs, and matches report geometry against the planned route. It displays incident type, affected road/location text, approximate distance ahead, delay severity, reported delay, and last-report time when supplied. Matching incidents are shown as markers on both the 2-D and 3-D maps. Automatic checks are enabled by default, stored locally, and throttled to once every five minutes; manual refresh is available. TomTom documents incident categories including accidents, traffic jams, lane/road closures, roadworks, flooding and broken-down vehicles, with optional report times and delay fields: [TomTom Incident Details API](https://docs.tomtom.com/traffic-api/documentation/tomtom-maps/v1/traffic-incidents/incident-details). The key may need separate Traffic Incidents API access; having Traffic Flow and Routing access does not guarantee it is enabled. The request is made directly from this browser, so the key is visible to the browser and request URL. This is a provider-reported feed, not a police or emergency dispatch feed. Coverage, location matching and reports vary, and a result saying no matching reports were returned does not mean the road is clear.
- Weather warnings and road conditions are advisory. Confirm severe weather with official NWS sources, obey road signs, and never interact with the app while driving; have a passenger operate it or stop safely.

- Alerts returned at multiple sampled points are consolidated by NWS alert ID (or a text fallback), retaining the nearest sampled distance. Spoken hazard announcements track each alert/report separately and suppress repeats for 30 minutes, while still showing the current findings on screen; newly detected findings are announced by priority, up to two at a time. This is a browser-session cooldown, not a persistent alert history.\n- Hazard findings are sorted by official NWS severity first (Extreme, Severe, Moderate, Minor, then Unknown), with the nearer report first within the same severity. Mapped roadwork/restriction reports appear after weather alerts. The compact map warning selects the highest-severity Severe/Extreme alert first and includes its severity and approximate distance. Spoken hazard announcements use the same order and a severity-based queue priority; Extreme can pre-empt Severe, and both outrank lower-priority prompts. This ordering does not mean a more distant alert is more immediate; read the distance and follow official instructions.\n- A compact red map alert appears when a checked route point has an official NWS **Severe** or **Extreme** weather alert. It shows the alert name and approximate distance ahead; tapping it opens the sidebar hazard details. It is hidden when the latest completed check finds no Severe/Extreme weather alert. This is a notice, not a safety guarantee; follow official instructions and posted road signs.

## Optional live traffic, congestion overlay and delay estimate
- The trip planner has an optional TomTom Traffic connection. The user supplies their own TomTom developer API key; no key is bundled in this public repository and no traffic calls are made until a key is saved locally.
- The key is stored in this browser's localStorage and sent from the browser to TomTom. It is therefore visible to the device/browser and in request URLs for this client-side app. Use a key restricted to the app's allowed origins where supported; do not paste a privileged server secret. For stronger key protection, move traffic requests behind a server-side proxy and keep the key in a server environment variable.
- **Live traffic colors:** TomTom relative-flow raster tiles can be toggled on the 3-D MapLibre map and the 2-D Leaflet map. The overlay is restored when the 3-D map style/theme changes.
- **Road speed comparison:** When a route and key are available, the app samples up to four points ahead on the route using TomTom Flow Segment Data, displaying current speed, free-flow speed, congestion band, provider confidence when supplied, and reported closure status. Automatic refresh is throttled to once every five minutes; the sidebar button can request an immediate refresh.
- **Estimated extra time:** The app averages the sampled current/free-flow speed ratios and applies that ratio to the remaining baseline route duration. This is an indicative sampled estimate, not a traffic-aware route calculation, not a guarantee, and not a substitute for a routing engine that recalculates the route with live traffic. It can be inaccurate when samples are sparse, low-confidence, on different road classes, or do not represent the remaining route.
- TomTom's official docs describe current speed, free-flow speed, current/free-flow travel time, confidence, and road-closure fields in Flow Segment Data: [Flow Segment Data documentation](https://docs.tomtom.com/traffic-api/documentation/tomtom-maps/v1/traffic-flow/flow-segment-data). Raster flow tiles are described in [Traffic Flow service documentation](https://docs.tomtom.com/traffic-api/documentation/tomtom-maps/v1/traffic-flow/traffic-flow-service). TomTom currently lists free monthly request allowances by traffic API, which can change; check [TomTom pricing](https://docs.tomtom.com/pricing) before relying on quotas.
- Live traffic requires an active TomTom account, Traffic API access, a valid key, network connectivity, and available provider coverage. If no key is configured, the app continues to work with its existing map and non-traffic route estimate and clearly indicates that live traffic is not connected.

## Traffic-aware alternative routing and guarded rerouting
- **
- **Weather radar and storm timing:** the radar overlay uses Pirate Weather's LibreWXR-compatible endpoint for observed precipitation and its 90-minute nowcast (10-minute steps), with RainViewer used only as a past-radar fallback if the primary feed is unavailable. Radar is shown as map tiles on both 2-D and 3-D maps; frame labels distinguish observed from forecast. The radar timeline includes Play/Pause animation, Older/Newer frame stepping, and Slow/Normal/Fast playback speeds. Playback runs from the oldest loaded observed frame through available nowcast frames and stops at the end; pressing Play replays the sequence. Pirate Weather describes this radar feed as beta, so gaps or delays are possible. The app also samples Open-Meteo hourly forecasts at up to four points along the active route and estimates the weather at the expected arrival time for each point using the planned route duration. It highlights the first route point where precipitation is forecast. Weather cards now use distinct visual labels for rain, snow, possible freezing precipitation/ice, thunderstorms, fog or low visibility, high winds, cloudy conditions, and clear conditions. Severe indicators are highlighted separately from ordinary rain/cloud. This is not pixel-level radar tracking, a storm-motion extrapolation built by the app, or a precise storm-crossing ETA; hourly forecasts and route ETAs can change. Radar forecast frames and hourly route forecasts are separate data products.
Severe-weather and dangerous-condition avoidance:** the **Avoid routes through severe weather and dangerous-condition reports** setting is enabled by default. It excludes candidate routes that intersect currently loaded official NWS severe/extreme alert polygons for selected high-risk events (such as flooding, ice/winter storms, blizzards, tornadoes, hurricanes, thunderstorms, and high-wind warnings), and routes passing close to currently loaded TomTom reports for fog, dangerous conditions, ice, wind, or flooding. If the current route intersects one of these loaded risks, the app can offer a filtered alternative even when it is slower. Weather forecasts alone do not mark roads as closed; ordinary rain/snow forecasts are displayed as cautions rather than treated as impassable. This is a conservative screening aid, not a guarantee of safety or road passability; alert boundaries, incident coverage, and candidate routes may be incomplete.


- **Reported road-closure avoidance:** the traffic route comparison can exclude candidate routes that pass within 500 m of a currently loaded TomTom-reported full road-closure incident. The setting **Avoid routes near reported road closures** is enabled by default and can be turned off. It only evaluates incidents already fetched for the current route corridor; alternate roads may have incidents outside that corridor, so this is not a guarantee that a route is clear. If every returned candidate conflicts with a reported closure, the app refuses to switch and tells the driver to follow official signs and local detours.
- With a TomTom API key that has Routing API access, the sidebar offers **Find a faster traffic-aware route**. It calls TomTom Calculate Route with live traffic enabled, asks for up to three alternatives, and requests human-readable guidance, traffic sections, and lane sections. TomTom's documented response includes route geometry, travel time, traffic delay, and optional guidance instructions.
- The app compares the fastest returned TomTom route estimate with the remaining time estimate of the currently displayed route. It offers a switch only when the estimated saving is at least 3 minutes and 10% of the remaining baseline time. The user can apply the suggested route with one tap.
- **Traffic monitoring during a trip is OFF by default.** The separate **Monitor traffic during an active trip** setting can be enabled to recheck traffic-aware alternatives on fresh GPS updates, throttled to about once every five minutes. Monitoring displays a comparison and a suggested route for review; it does not change the route by itself. Each completed comparison displays its local last-checked time so you can judge how fresh the displayed estimates are. When spoken guidance is enabled, a monitored route suggestion can also be announced aloud; automatic route changes remain governed by the separate opt-in setting. Automatic checks also pause if the GPS fix is missing, older than 15 seconds, or less accurate than ±75 metres. They pause when GPS places the vehicle more than 0.5 km from the planned route, because the remaining-time comparison may be unreliable while off route. Manual traffic checks remain available. The setting is stored locally on the device.
- **Stale-suggestion protection:** a suggested traffic route is cleared before a new comparison, tagged to the trip's current origin/stop/destination coordinates, and discarded if the trip changes while the provider request is running. The **Use faster traffic-aware route** action also refuses suggestions older than five minutes or belonging to a different trip; run a fresh comparison before applying them.
- **Automatic switching is also OFF by default.** If the user separately enables it, monitored checks can apply a returned route automatically only when it meets the normal saving threshold (at least 3 minutes and 10% faster), or when a currently loaded closure/severe-weather conflict is detected on the current route. This setting is stored locally and can change the displayed route without a confirmation prompt; enable it only if that behavior is desired.
- When applied, the app replaces the displayed route geometry, remaining distance/time, and voice/HUD maneuver list with the TomTom route's returned geometry and guidance instructions. It retains the selected destination and intermediate stops. The Google Maps handoff remains a separate navigation app and may calculate its own route when opened; the app does not claim to force Google Maps to follow the TomTom geometry.
- This is a route recommendation based on provider estimates, not a guarantee that the route is clear or safe. Provider coverage, API quotas, network availability, and changing traffic can affect results. Always obey road signs and never interact with the app while driving; have a passenger operate it or stop safely.
- Official references: [TomTom Calculate Route](https://docs.tomtom.com/routing-api/documentation/tomtom-maps/v1/calculate-route) documents live traffic routing, route alternatives, travel time, and traffic delay; [TomTom Guidance Instructions](https://docs.tomtom.com/routing-api/documentation/tomtom-maps/v1/guidance-instructions) documents text instructions, announcement points, and lane sections.


## TomTom live incident alerts along the route
- The Trip Planner includes a separate Live Incidents panel for provider-reported accidents, jams, lane and road closures, roadworks, flooding, dangerous conditions and broken-down vehicles. It requires a TomTom key with Traffic Incidents API access; the existing Traffic Flow/Routing permissions do not guarantee this product is enabled.
- The app samples up to four small bounding boxes along the remaining route, deduplicates reports, and compares incident geometry with the planned route. It displays the event description, road names/references when supplied, approximate distance ahead, delay magnitude, estimated reported delay and last-report time when supplied. Markers appear on both map modes and are restored after 3-D style changes.
- Automatic checks are enabled by default, saved locally, and limited to one check cycle every five minutes. Manual checks are available. An independent **Speak new incident warnings aloud** option is available and saved locally; when enabled, the app speaks newly detected incidents ahead (up to two per check, within 20 miles) once per incident ID for the current page session. Voice warnings use the browser's speech synthesis and may require the user to interact with the page first, especially on iPhone. They can be delayed or unavailable depending on browser audio permissions and device state; they are not a substitute for attentive driving. The service data changes frequently; TomTom's Traffic Model ID documentation describes synchronized freshness identifiers, while this implementation requests the current present incidents without pinning a shared model ID.
- Incident geometry and route matching are approximate. A report can be near a parallel road, outside the sampled corridor, stale or absent. No incidents returned does not mean the route is clear. This is not a police/emergency dispatch feed, crash guarantee, or substitute for road signs and official alerts. The API key is stored in browser localStorage and sent directly to TomTom; restrict it where supported and do not use a privileged server secret.

## Forecast weather markers on both maps
- When route weather is refreshed, each successful forecast sample is placed at its actual sampled route coordinate on the 2-D Leaflet map and the 3-D MapLibre map.
- Weather pins show the forecast category icon; tapping a pin opens its forecast category, description, temperature and rain probability.
- Markers are refreshed with the route forecast and cleared when there is no active route. They are also rebuilt after the 3-D map style changes.
- Forecast markers represent hourly forecast samples at estimated arrival times, not live road-surface observations or exact storm boundaries. Forecast coverage and timing are approximate.

## Adjustable precipitation radar overlay
- The radar overlay is displayed on both the 2-D Leaflet map and 3-D MapLibre map when enabled, using the selected observed or available nowcast frame.
- A radar opacity slider adjusts the overlay from 15% to 90% so roads, route lines and map labels remain easier to see. The chosen opacity is saved locally on the device.
- The overlay is restored after 3-D map style changes. Radar imagery availability, forecast-frame availability, update timing and zoom coverage depend on the public radar provider.
- Radar pixels show estimated precipitation intensity, not exact precipitation at the road surface and not a confirmed road hazard. Check official weather alerts and current conditions.


## On-map radar legend and frame type
- When the radar overlay is enabled, a compact legend appears over the map in both map modes. It identifies the currently selected frame as **Observed** (radar imagery) or **Forecast / nowcast** (a provider-supplied short-range projection), and shows the selected frame time.
- The observed and forecast swatches are explanatory labels; they do not represent a pixel-level probability scale or a road-condition rating. The legend follows the selected frame while stepping or animating and disappears when radar is switched off.
- If the fallback provider supplies only historical frames, the legend labels those frames as observed and does not imply a forecast is available. The forecast label appears only when the selected frame is tagged as a provider nowcast.

- The forecast legend row is hidden when the active provider response contains no nowcast frames. In that case, the frame note explicitly says **Observed only**; this prevents the RainViewer past-radar fallback from appearing to offer a forecast.

- The map legend can be collapsed to a small status strip or expanded to show the observed/forecast key and selected frame time. Its open/collapsed choice is saved locally on the device, and the legend can be collapsed to leave more of the map visible.


## Official weather-alert lifecycle and change handling
- Weather-alert records retain the NWS alert identifier, severity, event, effective/onset time, end/expiry time, message type, urgency and certainty where supplied.
- Alerts with a reported end or expiry time already in the past are filtered from the displayed hazard list.
- The hazard cards show official end/expiry and effective times when available. An alert that changes severity or event can trigger a fresh voice announcement because its announcement signature changes.
- After every sampled NWS point responds successfully, announcement cooldown entries for weather alerts no longer returned by the active feed are cleared. If the same official alert later becomes active again, it can be announced again.
- If an NWS request fails, the app does not treat the missing response as proof that an alert was cleared. Existing severe map-banner information is retained during partial failures unless a current severe result is available.
- NWS results are point-based samples along the route, not continuous coverage of every road. Updates depend on the next successful check; this does not replace official alerts, road signs or emergency instructions.


## Staged approaching-hazard voice warnings
- During an active GPS-guided route, newly checked weather-alert and mapped roadwork/restriction findings are anchored to the route progress at the time of the check.
- When voice hazard announcements are enabled, the app can announce staged proximity warnings at approximately **1 mile**, **½ mile** and **¼ mile** as the vehicle approaches a reported hazard.
- Each stage is announced once per report during the current browser session; a later stage can still be announced as the vehicle gets closer. The shortest-distance stage receives a higher speech priority.
- Distances are estimates based on the route sample point and route progress, not exact boundaries of a weather-alert polygon or a verified roadwork location. GPS route matching and report coverage can be imperfect. Keep watching the road and follow official signs; do not rely on these warnings as a safety guarantee.


## Route-specific hazard matching
- When an NWS alert includes polygon geometry, the app checks the planned route line against that polygon and omits the alert from route hazard results when the sampled route does not intersect it. The displayed distance is based on the first matching route point still ahead of the vehicle, when available.
- Mapped roadwork/restriction ways are requested around the upcoming route sample, then their returned map centers are checked against the route. The app only lists these results when the mapped center is within approximately **125 metres** of the planned route and is not substantially behind the vehicle.
- Roadwork distance is estimated along the route to the nearest mapped center; the card also shows the center's lateral distance from the route. This reduces nearby-but-off-route noise, but a way's center is not its full geometry: a long roadwork way that crosses the route may be missed, and a nearby parallel road may still be close.
- Weather polygon matching samples the route's available geometry points, so very small intersections between sparse route points can be missed. Alerts without usable polygon geometry remain point-sampled and are labelled accordingly.
- These are best-effort filters over public NWS and OpenStreetMap data, not a verified live road-closure database or a guarantee that a route is clear.


## On-map route hazard markers
- Official weather alerts and mapped roadwork/restriction findings that have usable coordinates are now marked on both the 2-D and 3-D maps. Weather markers use the first sampled route point inside the alert polygon when polygon geometry is available; point-sampled alerts use the NWS sample coordinate. Roadwork markers use the returned OpenStreetMap way center.
- Tap a marker to see the event/name, severity or map status, approximate miles ahead, and (for roadwork) lateral distance from the planned route. Weather markers also show the alert end/expiry time when supplied.
- Markers refresh with each completed hazard check and are rebuilt after a 3-D map style change. Missing or unusable coordinates are not guessed, so some listed findings may have no map pin. Polygon intersection is based on sampled route vertices and the mapped roadwork marker is a way center, not a surveyed work-zone boundary.


## Traffic detour comparison details
- Traffic-aware route checks display the current remaining-route estimate and each returned TomTom alternative's estimated travel time, distance in miles, reported traffic delay, and time difference against the current estimate.
- The fastest alternative that passes the enabled loaded-closure and severe-weather checks is labeled recommended. Rejected alternatives identify which currently loaded report caused the rejection.
- A route can still be unavailable or unsafe despite passing these checks. TomTom access, current traffic data, and network connectivity are required; estimates are not guarantees.

## Quick hazard selector on the driving map
- After a successful hazard check, up to eight findings with usable coordinates appear in a compact horizontal selector over the map. The selector distinguishes severe weather alerts from mapped roadwork/restrictions and shows each report's approximate distance ahead.
- Tap a report to move the active 2-D or 3-D map to its mapped point and open the corresponding marker popup. The selector hides when no located findings are returned; reports without reliable coordinates remain available in the sidebar list.
- This is a convenience control for a passenger or when safely stopped. Do not operate the app while driving; hazard distances and public-source locations remain approximate.

## Select a hazard and locate it on the map
- Each road hazard result with a usable coordinate includes a **Show on map** action. Selecting it moves the active 2-D or 3-D map to the reported point and opens that marker's details popup.
- Findings without reliable coordinates remain in the list without a map-jump action. The map jump uses the current map mode and does not change the route or start navigation.


### TomTom key verification
- The Traffic settings include a **Test TomTom Traffic Flow key** action. Saving a key also attempts this check automatically when a usable GPS fix or route start is available.
- A successful check confirms the key can retrieve Flow Segment Data at the current road location and displays current/free-flow speed in MPH. HTTP 403 indicates the key is not authorized for Traffic Flow; HTTP 429 indicates a request limit.
- This check does **not** prove that Routing API or Traffic Incidents API access is enabled. Use the existing route-comparison and incident-check actions to test those services separately. The key remains stored locally in this browser and is never included in GitHub source.


## API Key Manager
- The Traffic settings now include an **API Key Manager** with up to ten locally stored provider-key slots. Each entry has a provider and editable label, is masked to show only its final four characters, and can be removed.
- The existing TomTom traffic key is automatically imported into the manager as **TomTom primary** on the device when no TomTom entry exists. Adding a TomTom key in the manager also activates it for the existing Traffic Flow, traffic-aware Routing, and Incident features and starts the Traffic Flow test.
- Removing the active TomTom entry also clears the app's active TomTom key on that device. Other provider keys are stored for future integrations only; they are not represented as connected or functional until their feature integration is built and tested.
- The manager stores keys in browser localStorage on the current device. This is convenient but is **not a secure secrets vault**; use restricted client keys only, do not store privileged server credentials, and do not expect keys to sync to another browser or device.


### API Key Manager visibility and app refresh
- The API Key Manager is a separate top-level sidebar card, directly before the Live Traffic & Congestion card. It is not nested inside the traffic card.
- The service-worker shell cache version is incremented when the app shell changes so previously cached HTML is replaced on activation. If an older app view remains open, close and reopen the app or refresh the page once while online.


### Manual map movement and GPS follow
- Dragging the 2-D or 3-D map now pauses GPS camera-follow so the map can be explored without being pulled back to the vehicle position.
- The Follow car control changes to Following car when enabled and resumes centering the 3-D camera on fresh GPS updates. The vehicle marker continues to update while camera-follow is paused.
- GPS camera-follow runs only while the 3-D view is active; the 2-D map remains independently controlled.
- This is a browser GPS/map preview, not safety-certified turn-by-turn navigation.

### Full-screen maps and movable controls
- Both the 2-D Leaflet map and 3-D MapLibre map now occupy the full viewport; the app header and controls float above the map.
- Destination search, map tools, 3-D controls, speed and speed-limit panels, panoramic-view launcher, severe-weather alert launcher, and radar legend have drag handles and collapse/expand controls.
- Drag a panel by its small grip bar; tap − to collapse it or + to expand it.
- Panel positions and collapsed states are saved locally in the browser on that device.
- The map itself remains pannable; panel dragging starts only from each panel's grip.


### Movable-panel recovery after screen rotation
- If a panel has been dragged, its saved position is automatically clamped back inside the visible screen after a browser resize or phone orientation change.
- This prevents a previously saved control from becoming stranded partly or fully off-screen when switching between portrait and landscape. The adjustment is saved locally; panels that have not been moved keep their normal default placement.


### Movable driving guidance and hazard panels
- The on-map next-maneuver guidance HUD, quick hazard selector, and 3-D driving-view status note now also have movable grip bars and collapse/expand controls, alongside the existing map/search, speed, radar, and navigation controls.
- Drag the grip to reposition each panel, then use − or + to collapse or expand it. The position and collapsed state are saved locally on the device.
- Hidden guidance and hazard panels remain hidden when there is no active guidance or no located hazard result; the added panel wrapper does not display an empty control.
- Keep the maneuver HUD positioned where it does not obscure the road or other essential information. Use controls only while safely stopped or have a passenger operate them.


### Smoother compass and 3-D camera heading
- Compass readings are filtered with circular-angle smoothing so heading changes across 0°/360° do not jump through the full compass.
- In 3-D follow mode, compass-driven camera bearing updates are rate-limited and require a meaningful heading change, reducing rapid camera corrections from noisy device sensors.
- GPS and compass heading quality still depend on the phone, motion, calibration and browser sensor permissions. This is a visual aid, not a certified navigation instrument; keep attention on the road.


### Unified compass and GPS heading for 3-D driving view
- The 3-D car marker and direction-up camera now prefer the smoothed device compass heading when compass permission and readings are available; otherwise they fall back to GPS course and the last known heading.
- GPS camera-follow updates keep the compass bearing reference synchronized, reducing duplicate or stale compass camera corrections.
- Switching North Up / Direction Up resets the bearing reference immediately so the next compass update is compared with the active orientation.
- Compass and GPS headings remain device-dependent visual aids; verify surroundings and follow road signs.


### Compass sensor source and permission handling
- Compass setup now registers one standard device-orientation listener instead of two overlapping listeners, and repeated taps do not register duplicate handlers.
- The app accepts the iPhone compass heading when supplied, or an alpha heading only when the browser marks the orientation as absolute. Relative orientation readings are ignored because they are not a reliable north-referenced compass.
- Compass smoothing is reset when the sensor is enabled, and GPS course remains available as the fallback. Sensor availability varies by browser and device.


### Compass freshness and GPS fallback
- Compass readings are now treated as fresh for 10 seconds after the last valid absolute/device compass event. If readings stop arriving, the 3-D camera and vehicle marker fall back to GPS course or the last known course instead of trusting an indefinitely old compass value.
- The compass status is marked active only after a valid heading reading is received. This helps distinguish a granted sensor permission from an actually delivering compass sensor.
- Browser sensor delivery can pause in the background or vary by device; keep the app visible and verify directions safely.


### Low-speed GPS course stability
- GPS course is now used as a heading fallback only when the GPS reports movement of at least 3 mph, location accuracy is 50 metres or better, and the fix is no more than 10 seconds old.
- At very low speed, while stopped, or with a weak/stale fix, the vehicle marker keeps its last usable heading rather than following unstable GPS course values. A fresh device compass reading still takes priority.
- This reduces visual heading jumps at stoplights and parking areas; it does not improve GPS accuracy or provide certified navigation guidance.


### Default miles and feet with unit conversion
- Distance displays use **miles and feet by default**. Very short distances (under 0.1 mile) are shown in feet; longer distances are shown in miles.
- The **mi / ft** button in the top bar switches distance displays to kilometres and metres. Tap **km / m** to return to miles and feet.
- The selected unit system is saved locally on the device and remains selected after reopening the app. Route progress and newly displayed search distances use the selected units.
- Internal routing, GPS and provider calculations continue using their required metre-based values; only the user-facing distance presentation changes.


### Consistent distance units across map details
- Route weather map-pin labels, hazard-marker lateral distances from the route, and panoramic checkpoint labels now use the same selected distance format as the rest of the app.
- These labels default to miles/feet and convert to kilometres/metres with the top-bar unit toggle; internal coordinates and routing calculations remain unchanged.


### Route, weather and voice distance consistency
- Calculated route summaries, saved-route history, weather reports and weather alert text now follow the selected miles/feet or kilometres/metres preference.
- Forecast visibility uses the same distance formatter. Spoken turn-distance prompts and the no-upcoming-interchange distance also follow the selected unit preference.


### Selected units across route summaries and guidance
- Calculated route summaries and saved-route history use the selected distance units.
- Weather cards, route-weather alert summaries and forecast visibility use the selected units as well.
- Spoken turn-distance prompts and the fallback distance for the next mapped interchange also follow the unit toggle.


## 3-D driving marker GPS reliability
- Weak or inaccurate GPS readings may still be shown as an amber phone-location marker for diagnostic visibility, but they no longer move the 3-D driving car marker or trigger 3-D GPS camera-follow.
- The 3-D car marker and follow camera update only when a location fix passes the existing GPS usability checks (valid coordinates, accuracy at or better than 100 metres, and age no more than 30 seconds).
- Route progress, voice guidance, traffic checks, and hazard checks already require a usable fix; this change aligns 3-D marker movement with those safeguards.


## GPS coordinate validation
- GPS callbacks with missing, non-numeric, or out-of-range latitude/longitude are discarded before the app updates its current position, map marker, speed display, route progress, or driving view.
- A malformed reading does not overwrite the last accepted position. The app reports the invalid reading when it does not have a usable recent fix.


## Speed-limit lookup freshness
- A mapped speed-limit response is applied only if the phone still has a usable, fresh GPS fix and the vehicle remains within 0.12 miles of the location where the lookup began.
- If the vehicle has moved farther away or the GPS fix has become stale, the response is discarded, the old mapped limit is cleared, and the next GPS update can request the current road's limit.
- Mapped speed-limit data is informational only; always follow posted road signs and local restrictions.


## Automatic stale-GPS display timeout
- While GPS tracking is active, the app checks every five seconds whether its last accepted location is more than 30 seconds old.
- When the fix expires, the displayed speed and mapped speed limit are cleared, and speed-limit/overspeed alerts are paused until a fresh usable GPS fix arrives.
- This prevents old speed and road-limit readings from remaining displayed as current when the phone stops delivering location updates. The check runs only while GPS tracking is active and a previous fix exists.


## Route-response freshness safeguards
- Live traffic flow, traffic incidents, road-hazard checks, and route-weather forecasts capture a fingerprint of the active trip when each request begins.
- If the destination or ordered route stops change before a response finishes, the old response is discarded instead of being displayed as if it applied to the new route.
- This guards against delayed network responses from a previous trip contaminating the current route's traffic, hazard, or weather information.


## Immediate GPS-error display protection
- If the browser reports a GPS watch error (permission denied, location unavailable, or timeout), the app immediately clears displayed speed and mapped speed limit and pauses overspeed alerts.
- The app waits for a fresh accepted GPS fix before restoring speed and road-limit information. A permission-denied error also stops the active location watch.


## Speed-limit lookup cancellation after GPS loss
- Every mapped speed-limit lookup receives a request version. A GPS watch error or stale-GPS timeout invalidates any in-flight lookup immediately.
- A delayed Overpass response from before GPS loss cannot restore an old road's speed limit or overspeed alert after location has become unavailable.
- The lookup control is re-enabled while GPS reacquires; an older request cannot clear the busy state or disable a newer lookup when it eventually finishes.
- A new lookup can proceed after a fresh usable GPS fix arrives. Mapped speed limits remain informational; follow posted signs.


## Route calculation freshness protection
- Each road-route calculation receives a request version. If a newer route calculation starts, an older response cannot replace it or overwrite its status.
- Before applying a route response, the app confirms the selected destination and ordered intermediate stops still match the request.
- The app also requires a fresh usable GPS fix and discards a response if the vehicle has moved more than 0.25 miles from the captured route origin while the service was responding.
- When a response expires, the app asks for a new calculation instead of drawing a route based on an outdated starting point. This protects the preview; the external navigation app remains responsible for turn-by-turn guidance.


## Nearby place-search response ordering
- Every place/business search receives a request version. Starting a newer search makes any earlier search obsolete.
- The app checks that version after resolving the search center and after each network response, including the fallback address search.
- An older or delayed result cannot replace the current search results, and an older request error cannot erase a newer successful search.
- This protects result ordering when the user quickly changes the search phrase or category; it does not guarantee that every business is present in OpenStreetMap.


## Full-screen Panoramic Drive mode
- The Panoramic Drive button opens the 360° Street View viewer as a full-screen, edge-to-edge experience, with the map hidden underneath and a dedicated close control.
- The viewer requests Google Street View at the current usable GPS location, or the selected/map point when GPS is not available. Users can rotate the panorama to inspect the road ahead and either side where imagery exists.
- For a calculated route, panorama checkpoints are sampled at roughly quarter-mile intervals (about 1,320 feet, with a cap of 80 checkpoints for long routes). Auto-select switches to the next checkpoint when the vehicle is within about 120 metres, rather than 450 metres.
- This is still discrete Street View imagery, not continuous live 360° video or a guaranteed real-time camera feed. Google coverage and embedded-view availability vary by road; a blank viewer may require opening the point in Google Maps.


## Panoramic Street View forward-heading link
- The **Open in Google Maps** action now builds Google's documented Street View Maps URL with a requested camera heading, level pitch, and 80° field of view. This uses the public Maps URL format and does not require a Google Maps API key.
- For a selected route checkpoint, the heading is calculated from that checkpoint toward the next route geometry point. For a live GPS point on a calculated route, the app estimates the forward route segment; otherwise it uses a fresh compass reading, a fresh moving GPS course, or the last known drive heading when available.
- The embedded Street View preview remains the existing lightweight embed and may choose its own initial orientation. The heading is applied to the separate **Open in Google Maps** action; it does not continuously rotate or control the embedded iframe camera.
- Street View imagery still depends on Google's captured panorama coverage. It is not live video, continuous road footage, or a safety-certified driving camera.


## Closer Panoramic Drive route checkpoints
- Route panorama checkpoints are now sampled at roughly quarter-mile intervals (about 1,320 feet) rather than half-mile intervals, with a cap of 80 checkpoints for long routes.
- Each checkpoint button exposes its approximate distance from the route start and its estimated forward compass direction in the button's accessible label/title.
- The panorama status line reports the estimated cardinal direction and degree bearing. The direction is a route/compass estimate, not a guarantee of Street View camera alignment or imagery availability.


## Wider panoramic launch view
- The **Open in Google Maps** Street View link now requests a 100° field of view, widening the external panorama view so more of the roadway and roadside can fit on screen where Google's viewer supports the setting.
- This changes only the requested external Street View camera framing. It does not create live video, change the embedded preview's camera, or guarantee imagery coverage.


## Refresh panorama at the current GPS position
- The full-screen Panoramic Drive header includes **My GPS location**. Tap it to reload the embedded Street View request at the latest reliable phone GPS fix without closing the panorama viewer.
- If GPS is unavailable or stale, the control asks the user to wait for a fresh fix; it starts GPS tracking if tracking has not already been started. It does not pretend an old location is current.
- Refreshing the current GPS panorama resets the manual checkpoint selection so the next route checkpoint can be selected automatically when Auto-select is enabled and the vehicle approaches it.

### Adaptive Panoramic Drive checkpoint timing
- While route auto-select is enabled, the next Street View checkpoint is requested when the vehicle is within a speed-aware look-ahead distance: at least 120 metres, approximately 12 seconds of reported GPS speed when moving, and capped at 350 metres.
- This gives the external panorama request more time to load at road speed and reduces the chance of passing a checkpoint before it is selected. It does not make Street View live or guarantee that a panorama exists at every checkpoint.
- Manual checkpoint selection and the Auto-select ON/OFF control remain available. The trigger uses the current reliable GPS fix and only runs while Panoramic Drive is open.

### Live next-viewpoint progress in Panoramic Drive
- When a route is calculated, the full-screen panorama footer shows the next route viewpoint's distance from the current GPS position, using the selected miles/feet or kilometres/metres setting.
- When the phone reports a moving GPS speed, the footer also shows an approximate time to that viewpoint. This is a rough estimate, not a navigation ETA.
- Progress remains visible when Auto-select is OFF; the mode label makes it clear whether the app will switch viewpoints automatically or wait for manual selection.
- If no route is available or GPS is not fresh, the footer explains what is missing instead of displaying stale distance information.


### Route-following Panoramic Drive distance and off-route protection
- The next-viewpoint distance now follows the planned route geometry from the nearest route point to the next panorama checkpoint, instead of measuring a straight line that can cut across bends.
- The progress footer labels this as distance along the route; its approximate minutes remain based on the phone's reported GPS speed and are not a navigation ETA.
- If the nearest route point is more than a GPS-accuracy-adjusted 250–500 metres from the phone, the footer reports that the vehicle appears off the planned route and automatic viewpoint switching pauses. Users can still select a checkpoint manually.
- This is a conservative visual safeguard, not proof of road position; GPS accuracy and route geometry vary.


### Panoramic route matching at bends and intersections
- Panoramic progress now projects the GPS point onto the route line segments instead of choosing only the nearest route vertex. This gives a more accurate position and remaining route distance between geometry points.
- When reliable movement heading is available, or a fresh compass heading is available, route-segment direction is used as a tie-breaker when nearby segments are similarly close. This can help distinguish parallel or crossing route segments; it cannot guarantee the correct road in every complex interchange.
- The accepted route position does not move backward along the route during the same panorama session. Manually selecting a checkpoint advances the progress reference, and recalculating a route while the panorama is open rebuilds its checkpoints.
- Automatic checkpoint switching remains paused when the GPS position is too far from the planned route. GPS and map matching are approximate and must not be used as a substitute for watching the road or following navigation instructions.


### Street View coverage fallback and honest preview status
- When a panorama point is selected, the viewer displays a visible status explaining that Street View coverage cannot be confirmed from the embedded frame. It starts a 12-second wait window; if no confirmation is available, the status explains that the location may lack imagery or the preview may be slow/blocked.
- The app does not inspect Google's cross-origin iframe or claim that an iframe load proves Street View coverage. The existing **Open in Google Maps** action is the fallback for checking the selected point directly in Google's viewer.
- If Google Maps does not offer a panorama, close the full-screen viewer to return to the underlying 2-D or 3-D map. Closing cancels the pending status timer so an old point cannot update a later session.


### Clear route viewpoint transition labels
- Every selected route checkpoint now identifies itself as **route viewpoint X of N**, including whether it was selected manually or by route auto-select (the active mode remains shown in the progress footer).
- The same numbered viewpoint label appears in the Street View preview status and request note, so the user can tell which route point the app is trying to display while moving along the route.
- If the preview remains unconfirmed after 12 seconds, the fallback message names the exact requested viewpoint rather than showing a generic coverage warning. This is a request/status label only; it does not verify that Google imagery exists or has finished loading.


### Stable Panoramic Drive checkpoint switching
- Automatic route viewpoint changes now require the same upcoming checkpoint to remain inside the speed-aware look-ahead distance for at least two accepted GPS updates and 1.2 seconds before switching the Street View request.
- If the candidate changes, the vehicle moves outside the trigger distance, GPS becomes unusable, the vehicle appears off route, or Auto-select is turned off, the pending confirmation is cleared. Manually choosing a checkpoint, refreshing at GPS, opening a new panorama session, and closing the viewer also reset the pending confirmation.
- This short confirmation step reduces viewpoint jumps caused by a single noisy GPS fix. It can add a brief delay before requesting the next panorama, and it does not improve GPS accuracy or guarantee Street View coverage.


### Panoramic checkpoint trigger hysteresis
- After an upcoming viewpoint first enters its normal speed-aware trigger distance, the app allows that same pending viewpoint a 25% wider confirmation band while the two-fix/1.2-second GPS stability check is underway.
- This small hysteresis band helps prevent the confirmation from repeatedly resetting when GPS distance fluctuates around the trigger boundary. A different candidate, an off-route fix, unreliable GPS, or turning Auto-select off still cancels the pending switch.
- The 25% band applies only to an already-pending checkpoint; it does not widen the initial trigger for a new viewpoint. The feature remains an approximate GPS aid, not proof of road position or Street View availability.


### Manual Panoramic Drive viewpoint hold
- The full-screen Street View header now includes **Hold view: ON/OFF**. Turn it ON to keep the current panorama in place while inspecting the image; route auto-select will not request another checkpoint while the hold is active.
- Turn Hold view OFF to allow the normal GPS-stabilized automatic viewpoint selection to resume. The separate Auto-select control still governs whether route checkpoints can switch automatically at all.
- The hold resets when a new Panoramic Drive session opens or the viewer closes. It does not stop GPS tracking, pause route progress, or create continuous/live imagery.


### One-tap previous and next route viewpoints
- Panoramic Drive now has **Previous** and **Next** controls beside Auto-select, so the user can step through the route's panorama checkpoints without scrolling the checkpoint strip.
- Each action requests the chosen checkpoint, updates the active highlight, and advances the route progress reference. The controls stay disabled when no route checkpoints exist.
- At the first or last checkpoint, stepping stays at that endpoint; it does not wrap around to the opposite end. Automatic switching and Hold view continue to work independently.


### Panoramic viewpoint step-control state
- Previous and Next now disable themselves at the first and last selected route viewpoints, respectively, and expose matching accessibility labels.
- The controls refresh after manual selection, automatic GPS checkpoint switching, and route checkpoint rebuilds. If a route is cleared, both controls disable instead of retaining stale availability from the previous route.
- The Next control remains available before a manual checkpoint is selected when a route exists, allowing the first tap to open the route start viewpoint; Previous stays disabled until there is an earlier viewpoint.


### Accessible active panoramic viewpoint
- The currently requested route checkpoint now exposes `aria-pressed=true` on its checkpoint button; all other route checkpoint buttons expose `aria-pressed=false`.
- Selecting a different checkpoint, automatic GPS advancement, or opening a GPS/map panorama clears the previous active checkpoint state consistently. The visual highlight and screen-reader selection state now stay aligned.
- This indicates which viewpoint the app requested, not whether Google has confirmed imagery at that point.


### Panoramic checkpoint strip follows the active viewpoint
- When a route checkpoint becomes active, the horizontal checkpoint strip smoothly scrolls to keep that selected viewpoint near the centre of the visible strip.
- Newly built route checkpoint buttons start with `aria-pressed=false` until a viewpoint is actually requested; the active request then updates the visual highlight and pressed state together.
- This keeps the active route point easier to find on a phone with a long route and many checkpoint buttons. It does not change route geometry, GPS switching thresholds, or Street View imagery availability.


### Accessible current panoramic route step
- The selected/requested panorama checkpoint exposes `aria-current="step"` on the active checkpoint button. When another checkpoint becomes active, the previous marker is removed.
- This complements the existing pressed state and visual highlight so assistive technology can identify the current route step. It represents the app's selected viewpoint request, not confirmed Street View imagery.


### Panoramic checkpoint scrolling and motion accessibility
- When a route viewpoint is selected, the checkpoint strip scrolls the active button toward the centre of the visible strip.
- The scrolling behavior respects the device/browser `prefers-reduced-motion` setting: reduced-motion users get an immediate position change rather than an animated scroll; other users keep the smooth animation.
- This preference affects only the checkpoint-strip scroll animation. It does not change GPS tracking, route progress, or panorama requests.


### Keyboard navigation for panoramic route checkpoints
- When focus is on a route checkpoint button, Left/Right Arrow moves focus to the previous/next checkpoint without changing the selected panorama.
- Home and End move focus to the first and last checkpoint. Enter or Space uses the focused native button to request that viewpoint.
- Focus movement stops at the first/last checkpoint and does not wrap. Touch scrolling and the Previous/Next controls continue to work independently.


### Visible and in-view keyboard focus for panoramic checkpoints
- Keyboard-focused route checkpoint buttons now receive a high-contrast focus outline so the current focus is easy to distinguish from the selected panorama.
- Moving focus with the arrow keys scrolls the target checkpoint into view, centred horizontally where possible. It does not activate the checkpoint; Enter or Space still performs that action.
- Focus scrolling honours `prefers-reduced-motion`, using an immediate scroll when the device requests reduced motion.


### Add Panoramic Drive to a device Home Screen
- The sidebar includes an Install / Add to Home Screen guide. On iPhone it directs users to open the site in Safari, use Share, choose Add to Home Screen, and confirm Add.
- Browsers that support the `beforeinstallprompt` event can display their native install prompt from the same button. Other browsers receive browser-specific general guidance.
- The app reports when it is already running in standalone display mode or when the browser reports a successful installation.
- This installs the current web app shell; it does not install offline map tiles, offline Street View imagery, or native turn-by-turn navigation. Internet access is still needed for live map and imagery services.


### Adjustable external Street View framing
- Panoramic Drive includes a **View width** control for the separate **Open in Google Maps** Street View link. Cycle through 60°, 80°, and 100° requested fields of view; 100° is the widest offered by this control.
- The chosen width is used when opening the selected point in Google Maps, together with the estimated forward heading. It does not control the embedded preview iframe, which may choose its own framing, and it cannot add imagery where Street View coverage is unavailable.


### External panoramic viewing direction
- The **View direction** control cycles the separate **Open in Google Maps** Street View request through Forward, Right, Rear, and Left, using the route/compass forward bearing as its starting direction.
- This is a heading adjustment for the external Google Maps link only. It does not rotate the embedded Street View iframe or change GPS route following; the user can still drag the panorama in Google's viewer to look around.


## Offline connection awareness
- The Network status distinguishes a reported online connection from offline mode. Offline mode explains that only the cached app shell may be available; external map tiles, Street View imagery, routing, search and live data still require network access.
- If Panoramic Drive is open when the device goes offline, its coverage status explains that imagery cannot be fetched. When connectivity returns, the status clears the offline notice but does not claim that Street View coverage exists.
- This is an honest connectivity indicator, not a full offline map download or offline navigation feature. Browser network status can report a connection even when an individual provider is unreachable.


## Retry a panoramic preview
- Panoramic Drive includes a **Retry preview** control to reload the currently selected Street View point if the embedded preview is blank or stalled.
- Retry keeps the same selected GPS point or route checkpoint; it does not create imagery where Google Street View coverage is unavailable. **Open in Google Maps** remains the fallback for checking coverage outside the embedded preview.


## GPS quality in Panoramic Drive
- The panoramic screen displays the phone's reported GPS accuracy in feet and the age of the last accepted location fix.
- It labels a fix usable only when it meets the app's existing GPS validity rules (accuracy no worse than 100 metres and age no more than 30 seconds). Weak or stale readings are labelled and are not presented as a reliable current position.
- Accuracy is the phone/browser's reported estimate, not a guarantee of the vehicle's exact position or Street View imagery alignment.

## Keyboard access for Panoramic Drive
- Press **Escape** while the full-screen panoramic view is open to close it.
- Closing the panorama returns keyboard focus to the **Panoramic Drive** launcher, so keyboard and assistive-technology users can continue from the control that opened it.

## Movable map overlay controls
- Map overlay panels show a **MOVE** grip and a **− / +** collapse/expand control. Drag a panel by its grip; tap the control to collapse or expand it.
- Panel positions and collapsed states are saved locally on the device. The panel initializer also repairs a partially initialized panel so its grip and collapse control can be restored.
