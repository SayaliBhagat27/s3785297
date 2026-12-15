# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Sayali Bhagat
**Date:** 16 December 2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [x] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing existing data from AHN and 3DBAG

**Result**

![Exercise A1 result](figures/track-a/Output.png)
[OneDrive folder](https://universiteittwente-my.sharepoint.com/:f:/r/personal/s_bhagat_student_utwente_nl/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs%5Fbhagat%5Fstudent%5Futwente%5Fnl%2FDocuments%2FDigital%5FTwins%5FExercises%2FDigital%20twins%20exercise%2FExercise1&share=cgp0kH7CzY6nRImQiwXwt6i6EgUBNmo1ZNMdwrjeRNhLzpnlGQ)
_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I worked with AHN elevation data and 3D building models from 3DBAG to visualse the 3D representation of the University of Twente campus. In TerreSculptor, I processed the elevation data by adjusting the terrain dimensions, cropping the study area, correcting the elevation representation and resampling the data before exporting it as a 16-bit grayscale heightmap.

In Blender, I imported two 3DBAG tiles in OBJ format using LoD2.2, which provides a more detailed representation of buildings, including their roof geometry. I combined the two tiles, adjusted their coordinates and corrected their orientation. The combined model was then separated into individual objects to allow further modifications and exported in OBJ format._
- **What did you struggle with, and how did you solve it?**
  _As I had no experience with TerreSculptor and limited experience with Blender, it took some time to become familiar with their interfaces and tools. In TerreSculptor, understanding how changes in terrain spacing and scale affected the dimensions and elevation of the model was slightly challenging.
  In Blender, I faced difficulty locating the building model after changing the median X, Y and Z coordinates to zero. I spent quite some time navigating around the viewport trying to find the model. Eventually, I selected all the geometry and used the ‘Frame Selected’ option under the View menu, which automatically focused the viewport on the selected model._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _My proposed Digital Twin focuses on assessing the potential for adding one or two storeys to existing buildings in Enschede and analysing their impact on sunlight exposure in the surrounding neighbourhood.
  Working with individual building geometries is useful for my project, as I would need to modify selected buildings to simulate additional storeys while keeping the surrounding buildings unchanged. The exercise also highlighted the importance of maintaining consistent coordinates, orientation and scale, which are essential for accurate sunlight and shadow analysis._

### Exercise A2: _Making a 2D building plot in QGIS and exporting it to Blendere_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_[OneDrive folder](https://universiteittwente-my.sharepoint.com/:f:/r/personal/s_bhagat_student_utwente_nl/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs%5Fbhagat%5Fstudent%5Futwente%5Fnl%2FDocuments%2FDigital%5FTwins%5FExercises%2FDigital%20twins%20exercise%2FExercise2&share=cgqMC%5FXFXsxnRLnvYzLIDUMhEgUBsiExWkuw6QB1FEsrtp9dfg)_

**Reflection**

- **What did you do?**
  _I worked with QGIS and Blender to create and modify a proposed building layout on the University of Twente campus. In QGIS, I created a polygon shapefile using the Dutch RD New coordinate system and digitised a building footprint on the vacant land north of the Horst complex. I used the negative buffer and difference tools to create an open water area within the building footprint and connected it to the existing water network. 

In Blender, I imported both shapefiles using the GIS plugin and worked with vertices, edges and faces to modify the geometry. I merged the connecting vertices of the water polygons and reconstructed the faces of the building around the water area. I also used the Knife Project tool to identify where the water passes underneath the building. Finally, I added a reference image of the surrounding campus to provide spatial context to the model._
- **What did you struggle with, and how did you solve it?**
  _I found the Knife Project tool in blender slightly difficult to use, as it required selecting the objects correctly and positioning the viewport in Top Orthographic view. Also, confirming that there are no hanging walls in the mesh was slightly challenging. Aligning the reference image with the building and water features required manual adjustments to its scale and position._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _The exercise helped me understand how 2D spatial data from GIS can be transferred into a 3D modelling environment and modified according to specific requirements. For my Digital Twin, I would like to apply similar concepts through Python to generate additional storeys programmatically and compare different building configuration._

### Exercise A3: _Creating a 3D building in Blender_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_[OneDrive folder](https://universiteittwente-my.sharepoint.com/:f:/r/personal/s_bhagat_student_utwente_nl/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs%5Fbhagat%5Fstudent%5Futwente%5Fnl%2FDocuments%2FDigital%5FTwins%5FExercises%2FDigital%20twins%20exercise%2FExercise3&share=cgqs%5F9QoGxIsSa5PmRnaUTaVEgUBDDuD9Xqe11hzqIIplcdefA)_

**Reflection**

- **What did you do?**
  _I worked with the 2D building layout created in the previous exercise and developed it into a 3D building using Blender. I used the Extrude tool to add height to the building and create three floors. I used subdivision, inset and extrusion tools to create windows and add depth to the building façades. Different materials were assigned to the walls, window frames and glass to make the model more realistic. In the final steps I checked face orientation, removed overlapping vertices using Merge by Distance, corrected UV mapping and prepared the model for export in FBX format._
- **What did you struggle with, and how did you solve it?**
  _One of the main difficulties I faced was creating the entrance of the building. When I used the Loop Cut tool, the cuts extended across all the floors instead of being limited to the ground floor. To overcome this, I used the Knife tool, which allowed me to make cuts at specific locations and create the entrance without affecting the geometry of the upper floors._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _The exercise provided a better understanding of how building height and shape can be modified to represent different development scenarios. Checking face orientation and removing overlapping vertices are particularly important for my project, as errors in building geometry could affect sunlight and shadow calculations._

### Exercise A4: _Creating a 3D road network from OSM data_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_[OneDrive folder](https://universiteittwente-my.sharepoint.com/:f:/r/personal/s_bhagat_student_utwente_nl/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs%5Fbhagat%5Fstudent%5Futwente%5Fnl%2FDocuments%2FDigital%5FTwins%5FExercises%2FDigital%20twins%20exercise%2FExercise4&share=cgqOqrvMxkviRauVqP5KI8mXEgUBBvVkkIWsnEhnah0Bj%2DTzOQ)_

**Reflection**

- **What did you do?**
  _In this exercise, I started by filtering the OSM land use layer so that only parking areas remained, using an expression on the amenity field, and exported them as a separate Parking layer in the RD New coordinate system. I then clipped the road network to the project boundary, deleted the unneeded layers, and renamed the result to roads. To make the layer permanent, I removed about 75 unnecessary fields to get below the 250-field limit, added a Buffered field, and exported the roads to RD New so that buffer distances would be in metres. Because the roads were only lines, I gave them thickness with the buffer tool, working through the network by road type. For each type I selected the features by their highway and maxspeed attributes, buffered them using half the intended road width with a flat end cap, and marked them as done by setting Buffered to 1. I repeated this until the whole network was covered, leaving out features such as waterways that are not roads. Finally, I exported all the buffered road layers and the Parking layer as shapefiles into one folder, keeping all the accompanying files together, ready for import into Blender._
- **What did you struggle with, and how did you solve it?**
  _The hardest part was buffering the road network by type. Because the roads have different widths, I had to find the right attributes, mainly highway and maxspeed, and write a selection expression for each group. At first I wasn't sure which road types were in my data or what was left after the 50 km/h roads. I solved this by checking the unique values of the highway and maxspeed fields (Fields and Values, then All Unique) and working through the groups one by one. I also wasn't sure whether the buffer distance was the full road width or half of it. I realised it is half the width, so a distance of 2 gives a 4 m road, which was too narrow for a primary road. I fixed this by redoing the 50 km/h roads with a distance of 3 and checking widths against the satellite image in Google Earth. Finally, I had to keep track of which roads were already buffered. I solved this by setting the Buffered field to 1 after each buffer and adding AND "Buffered" is NULL to every expression, so no road was buffered twice and the leftover features, such as waterways, were easy to spot._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Although road network modelling is not the main focus of my proposed Digital Twin, it can help provide spatial context to the study area. Including roads, parking areas and other surrounding features alongside the 3D buildings would make the neighbourhood easier to understand and navigate._

### Exercise A5: _name of the exercise_

**Result**

_[OneDrive folder](https://universiteittwente-my.sharepoint.com/:f:/r/personal/s_bhagat_student_utwente_nl/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs%5Fbhagat%5Fstudent%5Futwente%5Fnl%2FDocuments%2FDigital%5FTwins%5FExercises%2FDigital%20twins%20exercise%2FExercise5&share=cgrLoHsWogWVQqswH2rQypCwEgUBuLM5aNDmzIr7p6lnTQU5LA)_

**Reflection**

- **What did you do?**
  _I used Twinmotion to turn my earlier GIS and Blender outputs into a 3D scene of the campus. I imported the height-map PNG as a landscape (2017 m wide, 2 m amplitude), then added the road network (FBX), rotated it and aligned it by hand against the terrain, and gave it an asphalt material. I imported the existing campus buildings (OBJ), scaled them by 10000% and positioned them over the roads. I then imported my own building, dug water areas into the terrain with the sculpt tools, and turned the starting ground into water. Finally I started a video in Media mode with several camera keyframes and began changing the terrain materials, such as the grass._
- **What did you struggle with, and how did you solve it?**
  _Outdated instructions: the guide was written for Twinmotion 2022.2.3 and an Education licence. I installed 2026.1 instead, where the Education Edition no longer exists, and several menus have moved. For example, the Settings tool was replaced by the Ambience panel, which is where I removed the backdrop by switching to Dynamic sky.
Flickering roads: the roads flickered because they sat at about the same height as the terrain (z-fighting). I fixed it by raising them above the terrain's highest point.
Buildings standing upright: the building model came in standing on its edge because the file uses Y as up and Twinmotion uses Z. Rotating the folder 90° on X laid them flat._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _I do not intend to use Twinmotion as the main platform for my Digital Twin, as my project requires quantitative sunlight analysis, automated geometry modifications and interactive scenario comparisons. I would prefer to develop these functionalities using Python and a web-based 3D visualisation platform.

I may still use Twinmotion for the final presentation or to create a short visualisation of the proposed development scenarios if time permits._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
