_Everything in the below workflow example is fictional and has no bearing on any situation, institution or event. Institutions and example destinations have been chosen purely for ease of convenience._

# Situation


## Mission
In order to facilitate an increase in the distribution of vital medical supplies, drones have now been cleared to take medical supplies between different medical institutions over populated areas. SEEDPOD is to be used to find the optimum routes between these destinations and inform the relevant authorities as to the Ground Fatality Risk of these routes. 


## Parameters

The aircraft parameters being used for this transportation is the Soton UAV SPOTTER. More information can be found on [their website](https://www.sotonuav.uk/Platforms). Our parameters can be checked using the **[Show Aircraft Data](https://github.com/aliaksei135/seedpod_ground_risk/wiki/User-Manual#aircraft)** button.

For this route, the UAV will be transporting vital and urgent medicines with the [Blackfield Health Centre](https://www.redandgreenpractice.co.uk/) (SO45 1XA) and the [Southampton General Hospital](https://www.uhs.nhs.uk/for-visitors/southampton-general-hospital) (SO16 6YD) being the start and end points respectively.  

The maximum Fatality Risk should be kept below 1e-7 fatalities-per-hour as much as possible (this parameter is used in the &Theta;* Algorithm).



# Setup

Using the **Add Layer** button at the bottom of the layer list, choose to add a Pathfinding layer and click next. The pathfinding window can be seen in Figure 1.

![Pathfinding add layer screen](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/pathfinding__add_layer_screen.png)

_Figure 1: Add Pathfinding Layer window._


### Start Point
In this scenario the user is unaware of the exact location of the Blackfield surgery, however, we do know the Postcode. Pressing the **Postcode** button adjacent to the start coordinates, filling in the correct postcode and pressing **Finish** will fill the start-point coordinates automatically. 


### End Point
As we know the point of the SGH, press the **Map** button adjacent to the end coordinates, zoom into the correct location and click on the SGH. This will bring up a green spot centred on your click, as seen in Figure 2.

![Workflow 1 map choice](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/wf1_coord_choose_map.png)

_Figure 2: Choosing an endpoint on the map._

### Algorithm

Considering that we have been given a threshold risk value, &Theta;* (pronounced Theta Star) is the algorithm that fits best. 

_N.B. The pathfinding algorithms are currently going through a rewrite. This page will be updated when a new version with this new system is released._

### Aircraft
As stated in the parameters, we will be using the pre-defined SPOTTER aircraft that can be chosen from the dropdown list. The parameters for this aircraft are shown below in Figure 3.

![SPOTTER Data](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/show_ac_data_menu.png)

_Figure 3: SPOTTER aircraft data._


### Other Parameters
Wind Speed and Direction will be set to 0kts and 000&deg;. As seen in the parameters section, the Risk Threshold will be set to 1e-7.


### Completed Layer Page

With all the above parameters set, the window will now look like the one in Figure 4.

![wf1 completed pf add layer page](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/wf1_complete_pf_layer.png)

_Figure 4: Completed pathfinding layer window._



# Generation

Once the **Finish** button on that window has been pressed, the layer will be added to the layer list on the left of the main window. At this point we are going to **delete the initial Fatality Layer** that was there when we loaded up the program. This layer was just acting as a placeholder and needs to be deleted before generation. To delete a layer, right-click on it and hit the **Delete** button.


### Setting Map Borders

The movable map should now be positioned to the size of data layer you want to generate. We obviously want to include both the start and endpoints, however, there needs to also be some space for the algorithm to 'manoeuvre' and potentially find alternate paths that may not be direct. An example of this can be found below in Figure 5, where the start and endpoints have been artificially added post-screenshot.

![Wf1 ungened](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/wf1_map_ungen.png)
_Figure 5: Ungenerated Moving Map with the start and endpoint annotated._



## Press **Generate**

The process of generation took around 30 seconds, and its progress can be monitored with the Progress Bar at the bottom of the page. The software will automatically create a data layer that corresponds to the aircraft chosen in the pathfinding layer. Figure 6 shows the generated data layer and path. Figure 7 shows just the data and path layer, with the 'crosshair' tool being used to also display the coordinates and Fatality Risk at any point on the layer.

![init wf1 gen map](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/wf1_map_init_gen.png)
_Figure 6: Initial post-generation window.

![Zoomed Data and Path](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/wf1_map_zoomed.png)

_Figure 7: Zoomed in feature of the data and path._



# Analysis


### Export Path
The path generated in Figures 6 and 7 can be viewed [here](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/example_Blackfield_path.geojson). This file is exported from the layer by right-clicking and using the **Export .GeoJSON** button.

### Path Analysis
Another option on the layer menu is **Show path data**. This will produce the window displayed in Figure 8, showing various risk values associated with the path as well as a graph of Fatality-Risk-per-Hour against Distance in meters. 

![wf1 risk analysis window](https://github.com/Zach10a/seedpod_ground_risk/blob/image_storage/static_data/wiki_images/Risk_Analysis_Window.png)
_Figure 8: Risk analysis window for the Blackfield bath._









