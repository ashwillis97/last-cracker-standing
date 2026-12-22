# Last Cracker Standing

A Christmas game show for the TV. Teams join on their phones with a QR code or a four-letter code.

1. Open the site on the TV (or a laptop plugged into it) and press **Use this screen as the TV**.
2. Teams scan the code and pick a name. Tick **Run the show from this phone** on one of them.
3. Press **Start the show**.

Everything is in `index.html`. The puzzles are in the `Q` list near the top of the script. The TV and phones talk through free public MQTT servers, so messages aren't private.
