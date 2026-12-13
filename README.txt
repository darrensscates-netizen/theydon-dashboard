THEYDON OPERATIONS DASHBOARD
============================

A single-file, wall-mounted information dashboard designed for an Amazon Fire
tablet. One screen shows the London Underground line status, Theydon Bois
westbound Central line departures, live road traffic on the main routes from
Theydon to central and west London, and a rain radar with the local
temperature.

There is no server, no build step, no framework and no API keys. The whole
dashboard is one file: index.html. Open it in a browser and it runs.

Current version: V32 (see the small version label at the bottom-right of the
screen, the <title>, and the "dashboard-version" meta tag in the file).


-------------------------------------------------------------------------------
1. WHAT IT SHOWS
-------------------------------------------------------------------------------

A single page with four panes:
  - TUBE STATUS      Service status for chosen London Underground / Elizabeth
                     lines. When a line is not running a good service, TfL's
                     own text description of the problem is shown in grey
                     under it (up to two lines, shortened if longer).
  - THEYDON WESTBOUND  Next westbound Central line trains from Theydon Bois.
  - THEYDON ROAD TRAFFIC  Live TfL road status for four routes from Theydon:
                     City of London      A406, A12, City Route
                     Heathrow            A406, A40, A4
                     Keston              A12, Blackwall Tunnel, A2, A20, A21
                     Lambeth/Westminster A12, A13, Inner Ring
                     Each route shows Clear, Minor delays, Serious delays or
                     Severe / closure (green, amber, red), with the affected
                     roads named. Below them, the two most serious current
                     incidents on those roads are shown with TfL's description.
                     M11 and M25 are NOT included (see 6. LIMITATIONS).
  - RAIN RADAR       Live rainfall radar over a dark map, centred on your
                     location, with 25 and 50 mile range rings. The current
                     local temperature (Celsius) is shown in the pane title.

The header shows the clock, the date and a NEXT REFRESH countdown (seconds until
the Theydon departures board or road traffic next update). The LIVE BRIEF bar at the bottom shows
the current status of each data feed (Tube status, Theydon, Roads,
rain radar, weather) as Live, Cached or Unavailable, in green, amber or red.

Each pane header shows "Last updated: HH:MM" for its data (and "(cached)" if
it is showing saved data because the service could not be reached).

Every feed keeps its last good result. If a service is unreachable, the panel
keeps showing that result marked "(cached)", but ONLY if it is less than one
hour old (setting cacheMs). After that the panel is cleared and shows
"unavailable", so out-of-date information is never presented as current.


-------------------------------------------------------------------------------
2. DATA SOURCES (all free, no keys needed)
-------------------------------------------------------------------------------

  Weather        Open-Meteo (temperature) api.open-meteo.com
  Tube / roads   Transport for London     api.tfl.gov.uk
  Rain radar     RainViewer               api.rainviewer.com, tilecache.rainviewer.com
  Map            Esri World Dark Gray     server.arcgisonline.com

If your home network uses a DNS filter, Pi-hole or firewall, allow the domains
in the right-hand column.

Please respect the terms and rate limits of these free services. Do not lower
the refresh intervals dramatically.


-------------------------------------------------------------------------------
3. INSTALLING IT
-------------------------------------------------------------------------------

Option A - GitHub Pages (easiest to maintain)
  1. Put index.html in a GitHub repository.
  2. Repository Settings > Pages > Deploy from a branch > main / root > Save.
  3. After a minute your dashboard is at
         https://YOUR-USERNAME.github.io/YOUR-REPO/
  4. Use that address as the start page on the tablet (see section 4).
     Edit the file on GitHub and the tablet picks up the change on its next
     reload.

Option B - local file
  1. Copy index.html onto the tablet's storage.
  2. Open it in the tablet's browser using its file:// address.
  It works this way, but updating means copying the file again.

Wi-Fi: there is NO Wi-Fi setting in the dashboard code. The tablet simply needs
a working internet connection. Join your Wi-Fi in the tablet's own settings
(Settings > Wi-Fi). If the connection drops, the dashboard retries
automatically, and reloads its data as soon as the network returns.


-------------------------------------------------------------------------------
4. FIRE TABLET KIOSK SETUP
-------------------------------------------------------------------------------

Menu names vary a little between Fire OS versions, so treat these as a guide.

Power and screen
  1. Keep the tablet plugged in. It will run continuously, so use a good
     charger. Check the battery now and then, since constant charging at
     full brightness is hard on a battery.
  2. Turn on Developer Options:
        Settings > Device Options > About Fire Tablet
        Tap "Serial Number" 7 times.
        Go back to Device Options > Developer Options.
  3. In Developer Options, turn on "Stay Awake". This keeps the screen on
     whenever the tablet is charging.
  4. Settings > Display: set a fixed brightness you are happy with, turn
     adaptive brightness off, and set the longest screen timeout as a backup.
  5. Lock the orientation (swipe down from the top and set Auto-Rotate to
     locked while the tablet is held the way you want it). The dashboard
     adapts to landscape or portrait; landscape is the main design.

Lock screen and interruptions
  6. Settings > Security & Privacy (or Lock Screen): remove any passcode so the
     dashboard is never hidden behind a lock screen.
  7. Turn on Do Not Disturb so notifications do not pop up over the display.
  8. Optional: switch off automatic system and app updates so the tablet does
     not restart or change behaviour unexpectedly. Check for updates manually
     now and then.

The browser
  Option 1 - Silk (the built-in browser)
     - Open your dashboard address and set it as the homepage.
     - Use the browser's full-screen / hide-toolbar option if your version
       has one.
     - Simple, but it can drift back to the normal browser interface and does
       not reload itself.

  Option 2 - Fully Kiosk Browser (recommended)
     - Download the ordinary Android APK from fully-kiosk.com in Silk (there
       is no separate Fire edition). First allow Silk to install apps:
       Settings > Security & Privacy > Apps from Unknown Sources > Silk.
       When you turn on Kiosk Mode, read the dialog and enable Fully Kiosk in
       Accessibility Settings; Fire OS needs this for the lock to hold.
       Some kiosk features need its paid PLUS licence; the basic version
       covers a lot of this.
     - Amazon account: Fully Kiosk does not need one. The tablet's own first
       setup may ask for one; some models offer Skip or Later. If yours
       will not continue without an account, a separate Amazon account just
       for the dashboard tablet keeps it off your main shopping account.
     - Useful settings (names may vary slightly by version):
         Web Content Settings   Start URL = your dashboard address
         Device Management      Keep Screen On = ON
                                Screen Brightness = a fixed value
         Web Auto Reload        Reload on network reconnect = ON
                                Auto reload on idle / periodically = optional,
                                e.g. once a day, to clear out any stuck state
         Kiosk Mode (PLUS)      Lock the tablet to the dashboard
         Launch on boot         ON, so it recovers after a power cut
     - Fully Kiosk also has screen on/off scheduling options if you do not
       want the display on overnight.

Troubleshooting the tablet
  - Screen goes to sleep: check Stay Awake, and that the tablet is charging.
  - Page stuck or blank: reload the page, or set Fully Kiosk to reload on a
    schedule.
  - A panel says "unavailable": check the LIVE BRIEF bar at the bottom, then your
    Wi-Fi and any DNS filtering.


-------------------------------------------------------------------------------
5. CHANGING IT FOR YOUR OWN LOCATION
-------------------------------------------------------------------------------

All the settings are inside index.html. Use your editor's Find to locate each
item below.

5.1 Your coordinates  (search for:  var C={ )
    Near the top of the <script> is a settings object called C:

        lat:51.6717, lon:0.1030,

    Replace these two numbers with your own latitude and longitude. This one
    pair centres the weather and the rain radar. To find
    them, look up your postcode on a site such as postcodes.io or right-click
    your house in Google Maps.

5.2 Time zone and language  (search for:  Europe/London  and  en-GB )
    "Europe/London" appears in the clock, date and timestamp code, and as
    "Europe%2FLondon" in the weather request. Replace every occurrence with
    your own zone (for example "America/New_York" and "America%2FNew_York").
    "en-GB" controls date/time wording, and the <html lang="en-GB"> tag. Change
    to, say, "en-US". The clock is 24-hour; set hour12:true for a 12-hour
    clock.

5.3 Temperature units  (search for:  deg(  and  °C )
    The dashboard shows Celsius. For Fahrenheit, add
    "&temperature_unit=fahrenheit" to the Open-Meteo address in the weather()
    function and change the "°C" text to "°F".

5.4 Local names on screen  (search for:  THEYDON )
    Change "Theydon Dashboard" in the <title>, "THEYDON OPERATIONS DASHBOARD"
    in the header, the "THEYDON WESTBOUND" and "THEYDON ROAD TRAFFIC" panel
    titles, the "THEYDON" text beside the temperature in the radar title, and
    the "Theydon" label in the LIVE BRIEF list (search for:  FEEDS ).

5.5 (no longer used)
    Headlines were removed in V28. The file cloudflare-worker.js is no longer
    needed and can be deleted from your repository.

5.6 London Underground lines  (search for:  lines: )
    C.lines lists the lines in the TUBE STATUS panel, using TfL line ids, e.g.
    "bakerloo", "central", "circle", "district", "elizabeth",
    "hammersmith-city", "jubilee", "metropolitan", "northern", "piccadilly",
    "victoria", "waterloo-city", "dlr", "london-overground".
    Two more things must match if you change the list:
      - the order list in renderTfl() (search for:  elizabeth:0 ) which sets
        the display order; add each line id with a number
      - the colour for each line in the style section (search for:  --central ).
        Add a colour variable and a matching CSS class for each new line.

5.7 Station board  (search for:  940GZZLUTHB )
    This is the TfL id for Theydon Bois station. Find yours at
        https://api.tfl.gov.uk/StopPoint/Search?query=YOUR+STATION&modes=tube
    The board keeps only trains going one way. That is the text
    direction==="inbound" (towards central London from Theydon Bois). Change it to
    "outbound" for the other direction, and edit the "THEYDON WESTBOUND"
    title and the "Westbound" fallback label.

5.8 (no longer used)
    The bus panel was removed in V28.

5.9 Outside London
    The Tube, station and road panels use the Transport for London service and
    only work in Greater London. Elsewhere, replace those panels with data
    from your own local transport provider, or delete them. The
    rain radar and temperature work anywhere.

5.10 Rain radar  (search for:  r50  and  [25,50] )
     The radar is centred on C.lat / C.lon. The pane is sized so the 50 mile
     ring nearly fills the shorter side. To change the range, edit the
     constant 50 in the r50 line and the [25,50] ring list, plus the
     "RAIN RADAR . 50 MILES" title. The map and radar are drawn at a fixed
     zoom, so very different ranges may look blurry or too coarse.

5.11 Road traffic routes  (search for:  routes: )
     C.routes lists each destination and the TfL road corridors on the way:
         {name:"Heathrow",roads:[/a406/,/^a40$/,/^a4$/]}
     Each road is a pattern matched against TfL's corridor names, so /a406/
     finds "North Circular (A406)" and /blackwall/ finds "Blackwall Tunnel".
     The dashboard reads the list of corridors from TfL each time, so it does
     not depend on TfL's internal ids. Corridors TfL covers include A1, A10,
     A12, A13, A2, A20, A21, A23, A24, A3, A316, A4, A40, A41, A406 (North
     Circular), A205 (South Circular), Blackwall Tunnel, Rotherhithe Tunnel,
     City Route, Inner Ring, Bishopsgate Cross Route, Farringdon Cross Route,
     Southern River Route and Western Cross Route. Add, remove or rename
     routes here; four routes fit the pane comfortably.
     C.roadIssues (default 2) is how many incident descriptions to list.
     Only active incidents rated Moderate, Serious or Severe are counted;
     Minimal ones (small works, temporary lights) are ignored.

5.12 Timings  (search for:  intervals: )
     C.intervals sets how often each feed refreshes, in milliseconds:
         weather 900000 (15 min)  tfl 120000 (2 min)  departures 30000
         roads 300000 (5 min)     radar 300000 (5 min)
     C.retryMs (default 60000) is how soon a failed road check is retried.
     C.cacheMs is how long (in milliseconds) saved data may be shown when a
     service is down (default 3600000 = one hour).

5.13 (no longer used)
     The speed and ping tests were removed in V28.

5.14 Screen size and layout  (search for:  --u: )
     The dashboard scales itself to the screen. All sizes in the style sheet
     are multiples of one fluid unit called --u. In landscape it is the
     smaller of (screen width / 1280) and (screen height / 800), so a
     1280 x 800 screen gives 1 pixel, a 1920 x 1200 screen gives 1.5 pixels,
     and so on. In portrait the reference size is 800 x 1280. To make
     everything bigger or smaller, change the 1280 and 800 numbers in the
     --u lines (smaller numbers = bigger text). The .55px value is the
     smallest allowed scale.
     Layout:  landscape shows the four panes in a 2 x 2 grid; portrait stacks
     them in one column.
     Scrolling:  if text does not fit (for example a larger font set in
     Fully Kiosk, or many delays), the Tube, Theydon and road panes scroll
     with a finger swipe. The pane title stays put, a fade at the bottom
     edge shows there is more below, and each pane returns to the top
     60 seconds after it was last touched (C.scrollResetMs, search for:
     scrollResetMs ). The rain radar pane does not scroll.
     Not scaled: the text drawn on the rain radar map (range ring labels and
     credit line) keeps a fixed size.

5.15 Version label
     When you change the dashboard, update the "dashboard-version" meta tag,
     the <title> and the small version label near the bottom of the page. The
     cachePrefix value stores saved data in the browser. Change it if you want
     to clear all cached data.


-------------------------------------------------------------------------------
6. LIMITATIONS
-------------------------------------------------------------------------------

  - Roads: TfL only reports on the roads it manages in London. The M11 and
    M25, which you are likely to use first from Theydon, are run by National
    Highways. Their live feed needs a free registered API key and may not
    allow a browser to read it directly, so it is not included. For the
    Heathrow and Keston trips the M25 is often the better route; check it
    separately.
  - Roads: the routes are fixed lists of corridors, not live route planning.
    A "Clear" route can still be slow in ordinary heavy traffic, since TfL
    reports incidents and exceptional delays rather than journey times.
  - Free services change. For example, a free map provider recently began
    watermarking its free tiles. If a panel breaks, the status panel and the
    browser's developer console (F12 on a computer) will show which service
    stopped working.
  - Rain radar: the free service limits zoom, so the radar is slightly soft.


-------------------------------------------------------------------------------
7. TESTING ON A COMPUTER
-------------------------------------------------------------------------------

Open index.html in a desktop browser and press F12 for the Console. Resize the
window to roughly landscape tablet proportions (for example 1280 x 800). Errors
from failed feeds appear in red in the Console.


-------------------------------------------------------------------------------
8. CREDITS AND LICENCES
-------------------------------------------------------------------------------

  - Weather data: Open-Meteo.com (CC BY 4.0)
  - Transport data: Powered by TfL Open Data
  - Radar: RainViewer
  - Map: Esri, HERE, Garmin, OpenStreetMap contributors

Add your own LICENSE file to the repository to say how others may reuse the
code.
