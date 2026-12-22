{
    "title":"IGC Flight Log Analyser",
    "app":"https://igc.neale.dev/",
    "link":"https://github.com/nealedj/igc-analyser",
    "description":"Open a flight log to see how much time you spent circling and how each climb went, one turn at a time.",
    "tags":["TypeScript", "Vite", "SVG"],
    "featured":true
}

An average climb rate can hide quite a lot. Looking at each turn separately makes it easier to see whether you got closer to the centre of a thermal or drifted away from it.

Drop an IGC file onto [igc.neale.dev](https://igc.neale.dev/). The analysis runs in the browser and the file stays on your machine.

## Reading the results

The first thing to look at is the split between circling and cruising. If you only spent 15% of the flight circling, a detailed critique of your thermalling probably isn't much use.

The analyser estimates wind from the drift of complete circles. It shows how many circles went into each estimate. If your logger took too few fixes per turn to tell how well you centred, it flags that too.

On the straight legs it estimates what the air was doing by allowing for the glider's own sink rate. That figure depends on how well the assumed polar matches the glider.

## Checking the calculations

The original analysis was in Python. The browser version is in TypeScript. Both run against the same sample logs so I can check the results against each other.

{{< iframe src="https://igc.neale.dev/" height="900" >}}
