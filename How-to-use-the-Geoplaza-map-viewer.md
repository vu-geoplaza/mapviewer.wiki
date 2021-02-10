# Creating a new map view
Open the viewer with an empty config file:
https://geoplaza.vu.nl/projects/viewer/?datafile=

## Add services
Click add service

Enter a service URL, this is everything up to and including the question mark:
e.g. https://geodata.nationaalgeoregister.nl/bestuurlijkegrenzen/wms?

Choose the corresponding service type, in the above case WMS. 

Click OK

The viewer will now analyze the available layers in the service and add them.

The layers should show up in the layer switcher on the left. (if you can't see the layers on the map change the order, this is a bug see [#43](https://github.com/vu-geoplaza/mapviewer/issues/43))

Note: at the moment you do not see error messages when adding the layers fails. Look in the console of the web developer tools of your browser. Well-defined services like those on PDOK or our own geoserver should work, but some servers will give an incorrect getCapabilities response.

Add more services as needed.

Note: at the moment it is not possible to delete a layer, but you can manually remove it from the config file if needed.

## Set defaults
Now set the the baselayer, the order and visibility of the layers and zoom into the region you would like as default.

## Donwload the configuration
Click save to download the json file with the map view configuration.

## The configuration file
You can open the json in a text editor to view or change it:
```
{
  "crs": "EPSG:3857",            # you will get this from the chosen base layer
  "title": "Geoplaza",           # This will be shown in the menu bar, change to the name of your map
  "url": "",                     # The above title is a link, set the url it should lead to here or leave empty
  "bbox": [                      # The viewer will zoom to fit this bbox in the browser window
    0.5855405979440327,
    51.523230185291254,
    11.132415597944032,
    53.603061046129284
  ], 
  "services": [
    {
      "url": "https://geodata.nationaalgeoregister.nl/bestuurlijkegrenzen/wms?",
      "type": "wms",
      "layers": [ 
        { 
          "id": "64921430-d56c-495f-8ab3-e8954c115533", # unique id, leave as is
          "title": "gemeenten",  # This is the title used by the web service, do not change
          "label": "gemeenten",  # This is the text shown in the layer switcher, change if needed
          "visible": true,
          "opacity": 1,
          "zindex": 99           # Layers will be ordered from highest zindex to lowest.
        },                       # delete the whole block to remove the layer
        {
          "id": "39eb0f7c-9096-4f30-b4ef-3050f60a504f",
          "title": "landsgrens",
          "label": "landsgrens",
          "visible": true,
          "opacity": 1,
          "zindex": 98
        },
        {
          "id": "082cda1a-92c9-475d-be44-a20104f40a36",
          "title": "provincies",
          "label": "provincies",
          "visible": true,
          "opacity": 1,
          "zindex": 100
        }
      ]
    }
  ]
}
```
## Using the config file
Give the file a sensible name and upload it to the server using sftp to the path `/content/data/mapconfig`

To show the map use the url parameter `datafile=/datasets/mapconfig/<your config file>`: 
e.g. https://geoplaza.vu.nl/viewer/?datafile=/datasets/mapconfig/curacao_data.json
(basically this is the url to the file: https://geoplaza.vu.nl/datasets/mapconfig/curacao_data.json, but you can leave out the hostname and protocol because it is on the same server)

## Show viewer on a Wordpress page/post
To embed the map view on the Geoplaza website you can use a shortcode in the page or post:
```
[gpzmap datafile="curacao_data.json"]
```
The path is not needed.

## Quick view a webservice
To quickly preview a supported geo web service use `https://geoplaza.vu.nl/projects/viewer/?url=<service url>&type=<service type>`

If you do not set the type, `wms` will be tried

e.g. [https://geoplaza.vu.nl/projects/viewer/?url=https://geodata.nationaalgeoregister.nl/bestuurlijkegrenzen/wms?](https://geoplaza.vu.nl/projects/viewer/?url=https://geodata.nationaalgeoregister.nl/bestuurlijkegrenzen/wms?)




