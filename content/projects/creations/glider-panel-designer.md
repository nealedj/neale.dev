{
    "title":"Glider Panel Designer",
    "image":"/img/projects/glider-panel-designer/rear.png",
    "app":"https://glider-panel-designer.neale.dev/",
    "link":"https://github.com/nealedj/glider-panel-designer",
    "description":"I spent a few hours with Claude making a tool to try out different instrument layouts for my PIK 20D.",
    "tags":["TypeScript", "React", "Vite", "SVG", "Playwright", "Python"],
    "featured":true
}

I'm replacing the instrument panel in my PIK 20D. Two instruments can fit side by side on the front and still get in each other's way behind the panel. There's also the question of whether the canopy will close.

I spent a few hours with Claude putting together a browser tool to try out different layouts. You can [open it here](https://glider-panel-designer.neale.dev/) and choose **File › Open PIK-20D example project** to see mine.

It's a planning aid only. Nothing it produces means a design is approved or airworthy. Panel changes still go through the normal inspection and approval route, and every dimension needs checking against the real parts before anything is cut. The app says so on screen and on every export.

The demo below starts in the 3D view of the PIK-20D example, then works through the front, rear and schematic views.

{{< video src="/video/glider-panel-designer-demo.webm" >}}

## The panel

The front view is for placing the instruments and checking the spacing between cutouts. You can print a full-size template across several sheets of A4.

![The PIK-20D example panel in the front view, with instruments, switch and fuses placed on the T-panel template](/img/projects/glider-panel-designer/front.png)

From the back you can see how much room the instruments take up and where the wiring will run. The view is mirrored, just as it would be if you turned the panel round.

![The rear view, mirrored as seen from behind, with looms routed across the back of the panel and off-panel parts leaving down the stem](/img/projects/glider-panel-designer/rear.png)

The same layout gives you a wiring diagram, a wire list and a list of parts.

![The schematic for the same panel: battery, main fuse, master switch and fuse bus on the left, instruments in the middle, antennas and pneumatic sources on the right](/img/projects/glider-panel-designer/schematic.png)

## Privacy

Everything runs in the browser. There's no server, no account and no telemetry. Work is autosaved in IndexedDB on your own machine, and nothing leaves it unless you export a file or share a link.

{{< iframe src="https://glider-panel-designer.neale.dev/" height="900" >}}
