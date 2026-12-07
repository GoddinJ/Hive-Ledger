HIVE LEDGER v0.8

UPDATE
Export a JSON backup from Settings first. Replace the six files in your existing GitHub Pages repository, commit and push. Keep the same hosting URL to retain local data. The storage key and existing schema version remain unchanged; health and treatment arrays and inspection cursor are additive. Do not commit personal JSON or CSV exports to a public repository.

QUICK START
Open the hosted app in Safari; optionally Add to Home Screen. The app starts with an empty eight-frame hive. Use the separate demo hive to explore the forecast. The bottom navigation has Overview, Inspect, Hive, More. More includes Health, Weather, History and Settings.

INSPECTION
The focused interface displays one frame face at a time. Select a comb symbol and tap eighths; select Erase to clear a mark. Adult coverage is separate; tap the amount, or choose No bees / Unknown. No other contents seen explicitly records absent categories as zero, with unallocated area distinct from empty drawn comb. Record queen sightings and optional individual queen/drone brood counts (blank = unknown, 0 = none). Queen counts exclude empty cups. Next side advances through the top box first, then lower boxes. The draft and cursor are saved automatically; Exit preserves the draft. Review allows date, notes, totals and saving. Inspection options includes the numerical sheet, moving frames, health and discard. Complete adult, open and capped brood observations are required for colony-wide forecasting.

HIVE
Drag frames to other slots or into storage, or select and tap destination. Rename, resize and feeder options are retained. Frame IDs and historical data remain stable. Larger frame buttons are under Settings > Display.

HEALTH
Record a frame-side observation via + Health, or a general observation via More > Colony health. Health entries are saved immediately and retained even if the inspection draft is discarded. Record varroa monitoring separately, with sample size and count for alcohol wash/sugar shake, or monitoring days and count for sticky boards. Rates are method-specific; no automatic threshold or diagnosis. Treatment records include product, date, quantity, placement, follow-up/removal date and completion. Enter dates from current NZ product instructions; no dose/duration recommendation. Mark completed only when all applicable strips have been removed. Active treatments and due/overdue status appear in Overview. Reminders appear only while app is open, not push notifications. Suspected AFB links to NZ Bee Health & Biosecurity guidance; no automatic reporting. Previous generic treatment events remain in History; they are not assumed active or converted automatically. Export structured health/treatment CSV from Health, or complete JSON from Settings. Health entries are not yet model inputs.

MODEL & DATA
Existing 250-simulation worker model and uncertainty assumptions retained. Latest complete inspection is forecast basis; configuration changes need a new inspection. Open-Meteo is optional; refresh weather manually. Local-only data, no sync; export regular JSON backups. See Settings for model assumptions. No disease, treatment efficacy, drone emergence, food balance or comb drawing model. Forecasts are illustrative scenarios rather than validated confidence intervals.

TEST STATUS
Mobile Chromium 393 x 852 viewport: focused entry, draft cursor and restoration, frame-side health record, varroa rate, treatment date and completion, inspection history linkage, demo forecast, and single storage tray tested using simulated storage. Browser navigation in this environment was blocked, so live service worker, actual persistence, deployment, touch/physical iPhone and weather endpoint remain unverified.


v0.8: History > Past inspection reconstructs a separate opening/closing configuration. Live inspections lock the opening arrangement until saved; then confirm the closing arrangement. Shared unused stock is separate from hive-reserved storage. Existing unverified stored frames remain reserved until explicitly confirmed never used. Forecast still uses opening observations and opening capacity; closing capacity not yet modelled.

Historical-only frames are archived until explicitly confirmed to be physically in storage.
