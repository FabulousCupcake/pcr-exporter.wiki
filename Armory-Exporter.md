## Usage
The plugin listens for a request to `/load/index` page, which typically happens at the beginning of the session.  
To ensure this is fired, just restart the game and reach the title screen.

The plugin works automatically and will send the results in the Logs page, in form of an importText.  
You can copy this and import it to the Armory to load your unit and equipment data.

## Preserving Target Rank data
If you'd like to preserve the target ranks set in your armory:

1. Go to the armory and generate an export text
2. Put this in the `Configuration` page under the Armory Exporter settings textarea

This will then be used as target rank data source when generating new importText.