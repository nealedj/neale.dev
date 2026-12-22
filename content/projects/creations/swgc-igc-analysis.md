{
    "title":"SWGC Flight Track Analysis",
    "app":"https://gordon.neale.dev/",
    "link":"https://github.com/nealedj/swgc-igc-analysis",
    "description":"Where do we fly on the approach to Usk? A map of a season's flying at South Wales Gliding Club.",
    "tags":["TypeScript", "React", "deck.gl", "MapLibre", "SQLite"],
    "featured":true
}

I wanted to see where we actually fly on the circuit and approach at Usk. South Wales Gliding Club keeps its flight logs in [gliding.app](https://gliding.app), so I put a season's worth of tracks on one map. You can explore it at [gordon.neale.dev](https://gordon.neale.dev/).

Flight tracks linked to named pilots are personal data, so the public site shows a code in place of each pilot's name. The demo below covers the 2026 season.

{{< video src="/video/swgc-demo.webm" >}}

## Getting the heights right

The logger records two altitudes. Neither tells you how high you are above the ground. Pressure altitude assumes a standard 1013.25 hPa atmosphere, and GNSS altitude is height above the WGS84 ellipsoid, about 50 m above sea level in South Wales. Each flight is calibrated against its own fixes on the airfield, and the geoid separation is taken out for the 3D view. Every height in the interface says which datum it uses.

Traces are resampled by distance before they're aggregated, because fixes are recorded at set time intervals and a slow glider would otherwise count for more.

## Looking at the approach

The density map shows the most common routes. To look at a particular point on the approach, draw a line across the tracks. The map shows how high each glider was when it crossed the line and how far across it was.

You can also look along the runway axis to see the spread of tracks either side of the median approach, or pick a handful of flights to view in 3D.

The map uses MapLibre and deck.gl. A nightly job downloads new IGC files from the club's logbook and indexes them in SQLite.
