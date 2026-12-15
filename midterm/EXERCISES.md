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

### Exercise A2: _name of the exercise_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A3: _name of the exercise_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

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
