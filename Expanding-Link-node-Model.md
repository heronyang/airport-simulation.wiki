This document describes the steps of expanding the existing SFO Terminal 2 surface data.

1. Copy `data/sfo-terminal-2` to `data/sfo-terminal-2-expaneded` (or any other name you like).

2. Obtain a copy of **[SFO Terminal 2](https://drive.google.com/open?id=14jY_EYduZOeGG5Wh1R0usi-0AfJoPtuk&usp=sharing)** and **[Full SFO](https://drive.google.com/open?id=1WapVcTcuVXaO4KJmKhf3bUI-FvExC4IM&usp=sharing)** airport data in Google Map format.

3. Add new nodes or links in the copied SFO Terminal 2 Google Map. You should grab the nodes and links from the copy of Full SFO Google Map. Make sure you follow the naming conventions whatever it is now, so things can be plugged into the simulator successfully later on.

4. Download the .kml file from the copied SFO Terminal 2 Google Map by clicking on "Export to KML/KMZ", and make sure you picked "Entire Map" and checked "Export to a .KML file (for full icon support, use .KMZ)."

5. Move the downloaded .kml file into `data/sfo-terminal-2-expaneded` and rename it as `airport.xml`.

6. Run `data/sfo-terminal-2-expaneded/generate_scenario.py` to generate a new scenario.

7. Run `python3 -m unittest discover tests` to make sure the name link-node model is correct and doesn't break existing test.