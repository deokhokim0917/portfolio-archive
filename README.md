# Deokho Kim, a playable resume

Open `index.html` through any web host (GitHub Pages: put these files in the `deokhokim0917.github.io` repo). The game opens immediately.

## Adding a new experience later
All content lives in one list, `DK.items`, near the top of `index.html`. Add one entry like this:

    {id:'intern', model:'vintage_spacecraft_instrument', cat:'Experience', short:'Chip Intern',
     title:'Semiconductor Intern', org:'Company name', when:'Jun 2027 – Aug 2027',
     b:['What you did, with numbers.','Another result.'], tags:['Tag'], links:[]},

The hall grows by itself: a new pedestal, object, banner and info card appear, and every counter updates.
For `model`, pick any free CC0 object from polyhaven.com/models, then add its optimized file to the `models/` folder (or just ask Claude to do it).
