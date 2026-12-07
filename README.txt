HIVE LEDGER v0.6

QUICK START
Open index.html in a desktop browser, or host the files together on a static HTTPS website. The app starts with an empty eight-frame hive. Choose “Try a separate demo hive” to explore example results without altering your real records. Use the hive selector to switch back.

ON IPHONE
Host all the files (index.html, manifest.json, sw.js and both PNG icons) in the same directory on an HTTPS static host, e.g. GitHub Pages. Open the hosted URL in Safari, tap Share, then Add to Home Screen. A file preview inside a messaging app may not support JavaScript, local storage or installation. The app can also be run without installation. Offline caching is intended after the first online load; this has not been verified on iOS.

RECORDING
1. Frames: create boxes, exchange frames, move them to storage, or record management events. IDs are unique within each hive. Use a consistent orientation for sides A/B.
2. Inspection: default Tap sheet shows eight comb marks per face. Select a symbol and tap marks. Adult bees use their own eight marks: tap the required coverage or No bees. No other contents seen explicitly records zero for absent categories; unallocated is not empty drawn comb. Leave unknown areas unknown if obscured. Queen sightings and exact queen/drone brood cell counts are optional, with counters and manual numeric entry. Queen cell counts exclude empty cups. Drone brood is recorded only as individual cells. Counts do not alter forecasts, and drone area is not deducted from estimated worker comb capacity. Earlier capped drone area records remain in JSON and CSV as legacy values, not converted to counts. Numbers and By frame remain available for coverage entry. Backups from earlier versions are compatible; export before upgrading.
3. Overview: forecasts start from the latest saved inspection and use its configuration. Changes afterwards are recorded but do not revise the forecast until the next inspection.
4. Weather: use approximate Christchurch coordinates or supply your own, then refresh when desired. Recent model data and 14-day forecast from Open-Meteo; no weather needed for baseline forecasts. Weather affects assumed egg laying, not development duration.
5. Settings: JSON backup includes all hives, management events, drafts, inspections and cached weather. CSV exports raw frame-side inspection records. Browser data is not synced. Export backups regularly.

MODEL
250 seeded simulations; default relative visual errors from the proposed working assumptions, plus rounding and cell/bee density uncertainty. Initial brood ages uniform by stage; worker development 9 open + 12 capped days; adult survival Weibull shape 2, seasonal lifespan assumptions and inferred laying rate. Forecasts are conditional scenario intervals, not validated confidence intervals. Same-sized full-depth frames are assumed within each hive; shallower supers, drones, forage supply, food consumption, drawing new comb, disease and swarming are not explicitly simulated. No calibration required. Settings explain assumptions.

TEST STATUS
Version 0.4: Browser-based tests with simulated storage passed for symbol marking, cell counts, queen sightings, saved draft restoration, legacy area and demonstration forecast. Live weather endpoint, actual browser storage persistence, offline service worker and iPhone installation not end-to-end tested in this environment. Not a hosted service. No real inspection records have been preloaded.

Weather API documentation: https://open-meteo.com/en/docs

Version 0.5: compact frame IDs and larger optional frame buttons. Select a slot to install/remove a frame feeder; displaced frames go to storage. Use Manage box to add/remove a top feeder. Feed volumes are management events, not food-model inputs. Existing backups and browser storage remain compatible. Back up before updating.

Version 0.6: drag and drop frames or tap to select; rename individual frames, renumber boxes and resize boxes. Frame labels are distinct from permanent internal IDs. Export backup before updating.
