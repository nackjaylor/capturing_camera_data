# Capturing Camera Data
We've all done it - gone to capture data for a project, run the calibration script and the reprojection just is not great.

Everyone should have a process, but let's face it: they're rarely written down.

## Before Capturing
1. Place a lens cap over the lens.
2. Capture 50-100 frames to characterise the sensor fixed pattern noise.
3. Average these frames (random noise proportional to 1/sqrt(num. frames)): what is left is the fixed pattern noise.
4. Print out a calibration target, and measure it with a pair of calipers.
5. Know the bit depth of your camera!

## Set the Camera
1. Run a live feed from the camera.
2. Adjust the aperture to fully open.
3. Focus the camera. Wide aperture = narrow depth of focus - focussing here ensures at higher f-numbers you remain in focus.
4. Switch to manual exposure/gain/etc.
5. Close the aperture to desired f-number/scene focus.
6. Adjust exposure/gain/etc. so the data matches what you're looking for.

## Calibrate
1. Tape the calibration target to a diffuse board. Ensure it is flat.
2. Capture a sequence of the target taking the full frame, then quaters of the image, then slight tilts across the image.
3. Perform calibration using your preferred calibration toolbox.

## Using multiple cameras?
1. Do something at the start of each image sequence to synchronise against (think clapper board).
2. Take physical measurements to compare calibration to.
