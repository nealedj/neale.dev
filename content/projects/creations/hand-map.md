{
    "title":"Hand Map",
    "app":"https://hand-annotator.neale.dev/",
    "link":"https://github.com/nealedj/hand-annotator",
    "description":"Hand therapists can mark up a diagram and save a copy for a patient's notes. Closing the tab clears the marks.",
    "tags":["TypeScript", "Vite", "SVG", "Playwright"],
    "featured":true
}

Hand therapists often sketch problem areas on a diagram for a patient's notes. [Hand Map](https://hand-annotator.neale.dev/) lets you mark a joint, add a note and download the annotated diagram as a PNG.

Choose the left or right hand and the palm or back. Marks snap to the nearest joint. Hold Alt or turn snapping off to put a mark elsewhere. Each type of problem has a letter as well as a colour so the diagram still makes sense in greyscale.

## Drawing the hand

There are four separate illustrations. The snap points sit over the joints, which don't always line up with the creases in the skin. The editor and the PNG export use the same SVG drawing.

## Privacy

The app keeps the marks and notes in the open tab. Download the PNG before closing it. Add any patient identifiers in the case file.

Spellcheck and autocomplete are off because they can send text to an external service. The app clears text fields when the page is hidden. Playwright tests in Chromium, Firefox and WebKit check for network requests, browser storage and changes to the URL, and check that going back or reloading gives you a blank diagram.

{{< iframe src="https://hand-annotator.neale.dev/" height="900" >}}
