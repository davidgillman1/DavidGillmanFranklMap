# Man’s Search for Meaning: A Story Map

A scrolling story map of Viktor E. Frankl’s *Man’s Search for Meaning*, made by David Gillman for JUS 338. It follows the places where the book happens (Vienna, Theresienstadt, Auschwitz-Birkenau, Kaufering, Türkheim, Bergen-Belsen) and the places that carry its ideas (the Rathausplatz speech, the Statue of Liberty and Frankl’s proposed Statue of Responsibility, San Quentin).

**Live map:** https://davidgillman1.github.io/DavidGillmanFranklMap/

## How to read it
- Scroll the left panel, or click a numbered marker, to move through the story.
- Marker colors follow the three mental phases Frankl describes in camp prisoners: blue (before Auschwitz), red (phase 1, shock), orange (phase 2, apathy and inner life), green (phase 3, liberation and return) and violet (the meaning he built afterward).
- Lines show approximate routes: Vienna → Theresienstadt → Auschwitz → the transfer train through Vienna and past Salzburg → Kaufering → Türkheim → back to Vienna, plus Tilly Frankl’s path to Bergen-Belsen (gray).
- Each stop ends with a question the book raises.

## How it’s built
- Template: [Leaflet Storymaps with Google Sheets](https://github.com/HandsOnDataViz/leaflet-storymaps-with-google-sheets) by HandsOnDataViz (same template as my Moïse Gadol map).
- Content lives in `csv/Chapters.csv` and `csv/Options.csv` (no Google Sheet or API key needed). Edit a row there to change a stop.
- Routes are GeoJSON files in `geojson/`.
- Basemap: Esri World Light Gray Canvas with place labels; some stops add Esri World Imagery satellite views. (CARTO basemaps now require an API key, so this map avoids them.)
- Small code changes from the template: place-name layer and max zoom in `index.html`, a glow instead of an orange recolor for the active marker in `css/style.css`, and a guard in `scripts/storymap.js` so route lines from a skipped chapter don’t linger.

## Sources
- Frankl, Viktor E. *Man’s Search for Meaning*. Translated by Ilse Lasch, Beacon Press, 2014. Page numbers in the map refer to this edition.
- Viktor Frankl Institut, “Frankl’s Vienna,” viktorfrankl.org.
- Stiftung Bayerische Gedenkstätten, *Landsberg-Kaufering erinnern*, landsberg-kaufering-erinnern.de.
- Bundeszentrale für politische Bildung, “Erinnerungsort Weingut II,” bpb.de.
- Photos from Wikimedia Commons, credited under each image with author and license.

## Credits
Code by [Ilya Ilyankou](https://github.com/ilyankou) and [Jack Dougherty](https://github.com/jackdougherty) / HandsOnDataViz (MIT License, see `LICENSE`), built with Leaflet, jQuery, PapaParse, Font Awesome, leaflet-providers, Leaflet.ExtraMarkers, jQuery-CSV and Lightbox.
