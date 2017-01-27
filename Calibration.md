_Notes from calibration video, circa Oct 2015. Meant as a quick reference only, assumes you've already watched the video. The steps in the video differ from the README._

## Calibrate Kinect

Measure what the Kinect reports it sees, and write out 3D extents to box layout file.

1. Mount camera, run `RawKinectViewer` and align so it covers sandbox area as best possible.

2. lay piece of cardboard over box to create uniform flat surface

3. In viewer zoom (mouse wheel) and pan (Z) so sandbox fills window

4. Press `1`, keep holding key down and _R-mouse >> Extract Planes_, let go `1`

5. _R-mouse >> Average Frames_. Display will stop jittering.

6. Postion cursor at top left of flat area (precision not needed). Press and hold `1`, drag
mouse to bottom right corner, let go `1`. 

7. Deselect _Average Frames_, remove cardboard.

8. For `2` assign _R-Mouse >> Measure 3D Positions_.

9. _R-mouse >> Average Frames_

10. For each corner zoom in tightly and capture position with `2`, don't
get the wall. Results print to shell window. Order: Lower left, lower right, upper left, upper right

11. From shell window copy the _Camera-space plane equation_ line and
the 4 lines of corner coordinates.

12. Edit or create `etc/SARndbox-1.6/BoxLayout.txt` and paste
coordinates. First line needs reformatting (strip text and replace `=`
with `,`). Last number in first line is "sea level" in cm from camera, lower it
10-15cm since the number reported is for the cardboard. Adjust later at
will.

Old:
```
Camera-space plane equation: x * (0.00404072, 0.103449, 0.994627) = -85.1394
(             -43.192,             -29.0281,             -89.6239)
(             45.7475,             -27.3534,             -91.3072)
(             -44.696,              36.1103,             -96.9365)
(             44.8658,              37.8738,             -95.8607)
```
New:
```
(0.00404072, 0.103449, 0.994627), -85.1394
(             -43.192,             -29.0281,             -89.6239)
(             45.7475,             -27.3534,             -91.3072)
(             -44.696,              36.1103,             -96.9365)
(             44.8658,              37.8738,             -95.8607)
```

## Align Topography

Measure what the projector displays relative to what Kinect sees. The tool saves the correction matrix automatically.

Run `CalibrateProjector -s 1280 800` (replace numbers with native pixel resolution of your projector). 

1. Move Calibrate window into the projector display and maximize
2. To key `=` assign _R-mouse >> Capture_, and `-` to _Capture
Background_
3. Align centre of alignment disc with the white cross-hair and press `=`. Projected circle must be green, but it doesn't have to be anywhere near the cross-hair. 
4. The cross-hair will move, align disc and capture point again with `=`. Repeat 5 or 6 times, until in the middle of the box.
   - Dig a sizable hole in the sand, until the bottom is exposed. Clear all objects and press `-` to extract background plane.
5. Continue aligning disk with white cross-hairs until red cross-hair appears (about 6 more times).

The red cross-hairs show how close the alignment results are. Move the disc all over the sandbox work area, seeing how close the alignment is. Within 3mm is acceptable, 0 is perfect (and unlikely ;-).



