Welcome to the MLV-App wiki!

Here we will try to write down a kind of user manual and how we realized the key features of MLV App.

# 1. Definitions
## Session
A session consists of a set of MLV clips. For each clip one receipt is saved.
## Receipt
A receipt contains all settings from edit area for one clip.

# 2. Menu
## 2.1 File
### New Session
Create a new empty session. If you are in a session, this session will be closed.
### Open Session
Opens an existing session from disk.
### Save Session
Saves the opened session to disk.

### Create MAPP Files
A MAPP file contains video frame index (absolute offsets to all video frames start in MLV). MAPP also includes audio frame index and all needed block header copies. Hence there is no need to open and scan MLV file second time at all. Audio index simplifies audio data access when this data is to be loaded. WAV file is not saved separately. So when MAPP is active and MLV does not contain audio, the second loading is lightning fast.

### Import MLV
This action imports (a) MLV file(s) to the session.

### FCPXML Import Assistant
This opens a dialog, which helps opening all used clips from a FCPXML project file. The assistant trys to find a MLV equivalent to the clips from the FCPXML project.

_Example: as first step for a project all recorded MLV files were opened and all clips were exported as proxy. As second step, the project was cut in a NLE. As third step, all used clips shall be graded and exported with maximal quality. Here, this assistant helps opening only the used clips to the session._

![bildschirmfoto 2018-08-11 um 16 05 49](https://user-images.githubusercontent.com/30245296/43992577-b5895d7e-9d80-11e8-9f80-7760144ab20d.png)

### FCPXML Selection Assistant
This opens a dialog, which helps selecting all used clips from a FCPXML project file. The assistant trys to find the equivalent clips in the session and selects them. The selection can be inverted.

_Example: as first step for a project all recorded MLV files were opened, some adjustments were made and all clips were exported as proxy. As second step, the project was cut in a NLE. As third step, all used clips shall be graded and exported with maximal quality. Here, this assistant helps removing the unused clips from the session. So the adjustments from step one don't get lost._

### Clip Information
Open a dialog, which shows the metadata from the MLV file.

### Export Selected Clips
This action exports the clips, which are selected in the Session List area, using the selected codec from Export Settings.

### Export Actual Frame
Export the frame shown in the viewer as PNG, uncompressed or lossless DNG file.

### Export Settings
Setup the export settings. They consist of the codec, codec option, debayer (demosaic algorithm), resolution (ffmpeg codecs only), framerate override (ffmpeg only & AVFoundation), Smooth aliasing (ffmpeg only), HDR blending (ffmpeg only), audio, post export script (OSX only).

Audio can only be exported, if framerate override is not activated and if chosen codec supports audio export.

CinemaDNG export only contains RAW Correction parameters and CutIn&CutOut applied. All other parameters from edit area don't affect the exported file.

MLV export only contains CutIn&CutOut applied. All other parameters from edit area don't affect the exported file.

Smooth aliasing smooths aliasing artifacts. This works best for clips with a very slight movement. 
_Note: Smooth aliasing runs when progressbar is at 100% and needs a long time to render._

Export setting presets can be saved and loaded. First setup a setting, then click "+" button. Rename a listed preset by doubleclicking. Load a preset by a single click. Delete a selected preset by clicking "-" button.

## 2.2 Edit
### Copy Receipt
First, this opens a dialog where the user is able to select the settings only, which shall be copied to another/other clip(s) from the session. The selected settings from the selected clip will be copied to clipboard.
### Paste Receipt
The receipt settings copied to clipboard will be pasted to all selected clips in the session list, or to the opened clip in the case of no selection.
### Export Receipt
This is the same like Copy Receipt, but the receipt is not copied to clipboard - it is saved to a file on disk.
### Import Receipt
This pastes a receipt which was previously saved to disk to all selected clips, or to the opened clip in the case of no selection.
### Reset Receipt
This resets all parameters from the receipt (in the edit area) to their default. _Note: a single parameter can be reset by doubleclicking on the slider handle._
### Use Default Receipt
Select a receipt and use it for all imported clips.

## 2.3 Playback
### Enable Audio Output
This enables/disables the audio output on playback.
### Remember Playback Position
This saves the last playback position for each clip loaded in the session. If a clip in the session is selected again, this last playback position is reloaded.
### Drop Frame Mode
There are two different playback modes: non drop frame mode, and drop frame mode. The first one shows all frames from the clip, when playing the clip. On slower computers this will look like slowmotion. In order to preview the clip in realtime (here: synced to real world time and synced to audio (if availlable)), drop frame mode can be used (all frames which can't be rendered and shown in time will be ignored).
### Debayer for Preview
This changes the demosaicing algorithm used for the viewer. The demosaicing algorithm is one of the most time consuming parts in the processing pipeline, depending on the chosen algorithm. On the other side preview quality also depends the chosen algorithm. The fastest algorithm is "Simple" and the (mostly) best algorithm is "AMaZE". 
### Better Resizer for Viewer
When enabled AVIR resizer is used for the viewer, when stretching is used in transformation groupbox. When disabled an algorithm with lower quality but higher speed is used.

# 3. Demosaicing Algorithms
![Demosaicing algorithm demonstation](https://pictshare.net/mzpqdk9o9j.gif)
### None 
No debayering will run. This just copies monochrome color information from RAW to shown picture. Depending on chosen WhiteBalance, the picture could be colored to one single color.
### Simple
This is a very fast but stupid demosaicing algorithm. It interprets a 2x2 pixel array (RGGB) to a color. This looks not very fine, consists of copying actions mostly. No interpolation is done at all.
### Bilinear
Is a very fast algorithm, and interpolates colors between the pixels. Looks better than "Simple".
### LMMSE
Zhang-Wu LMMSE Image Demosaicking - Color demosaicking via directional linear minimum mean square-error estimation.
### IGV
Bayer CFA Demosaicing using Integrated Gaussian Vector on Color Differences. Looks best on high ISO clips.
### AMaZE
Aliasing Minimization and Zipper Elimination. Looks best mostly.
### AHD
Adaptive Homogeneity-Directed interpolation is based on the work of Keigo Hirakawa, Thomas Parks, and Paul Lee.

# 4. Edit Area
## 4.1 RAW Correction
### Enable RAW Correction
Switch the whole RAW Correction block on/off.
### Darkframe Subtraction
Use this to remove static noise from the clip.
- Record with identical settings and identical equipment a clip with lens cap mounted. Some seconds are enough.
- Import MLV into MLVApp.
- Export this file as MLV, Averaged Frame. Now you have your darkframe.
- Import your clip.
- Go to RAW Corrections, press darkframe folder icon and select your darkframe. Static noise will be removed now.
### Fix Focus Dots
Cameras like EOS 100D, 700D,... have wrong colored focus dots in the image. These dots can be removed using this option. 

![bildschirmfoto 2018-09-23 um 13 38 08](https://user-images.githubusercontent.com/30245296/45927633-6e08a680-bf36-11e8-9211-878967e464c0.png)

Via drag and drop to the MLVApp window, new focus pixel maps can be installed. Additionally installed focus pixel maps are located next to the MLVApp executable. Get current focus pixel maps for your camera e.g. [from here](https://github.com/ilia3101/MLV-App/tree/master/pixel_maps/). The first number of focus pixel maps is the camera id:
* Canon EOS 650D, Canon EOS Rebel T4i, Canon EOS Kiss X6i: _80000301_
* Canon EOS 700D, Canon EOS Rebel T5i, Canon EOS Kiss X7i: _80000326_
* Canon EOS M: _80000331_
* Canon EOS 100D, Canon EOS Rebel SL1, Canon EOS Kiss X7: _80000346_
* Canon EOS M2: _80000355_

Using a Linux AppImage (read only archive) do the following to be able to install focus pixel maps:
- extract with --appimage-extract option (it creates a directory called: "squashfs-root")
- copy "ffmpeg" and "raw2mlv" executable in this newly created directory
- use ./mlvapp to run application from same directory
- now use drag and drop feature to load latest focus pixel maps

### Fix Bad Pixels
Use this option to remove dead pixels from the clip.

![bildschirmfoto 2018-09-23 um 13 40 08](https://user-images.githubusercontent.com/30245296/45927655-9ee8db80-bf36-11e8-9773-c64fa75507f5.png)
### Chroma Smooth
Smoothes chroma on RAW data.
### Vertical Stripes
Some cameras record vertical stripes. Use this option to remove them.

![bildschirmfoto 2018-09-23 um 13 41 59](https://user-images.githubusercontent.com/30245296/45927673-e2dbe080-bf36-11e8-9b40-bd57c8d34394.png)
### Dual ISO
Make sure the correct "Horizontal Pattern" is detected, or Dual ISO processing will fail.

If you see incorrect frames appearing randomly, try selecting "Frame-by-Frame Detection".

The ISO-based correction method provides a good starting point during the initial file load if Dual ISO metadata are present and the clip contains either a dark scene with no highlights or a bright scene with no shadows. In such cases, the histogram-based method may fail or produce an incorrect calculation because there are no complete histograms to match properly.

The histogram-based correction method requires you to select an appropriate frame with a wide (ideally full) dynamic range to achieve accurate results.

These two methods are used only to calculate the "Exposure Correction" and "Black Delta" values. Once calculated during the initial file load, these values are saved and remain unchanged. You can reset and recalculate them at any time by clicking "ISO" or "Histogram".

For best results, try using dark-frame subtraction with the same Dual ISO and bit depth settings, as this eliminates the need for "Black Delta" correction. With a properly matched dark frame, "Black Delta" should always be 0.

You can also try manually adjusting "Exposure Correction" by 0.05 (up or down) until the horizontal lines disappear. If that doesn't help, try adjusting "Black Delta".

For the best quality, use "AMaZE" or "RCD" interpolation. For faster previews and playback, use "Mean" interpolation.

### Pattern Noise
This is the pattern noise reduction algorithm by a1ex.

### RAW Black Level
Adjust the RAW Black Level if it was not correct in the metadata (mostly it is). If this parameter is wrong, picture shadows get pink or green.

### RAW White Level
Adjust the RAW White Level if it was not correct in the metadata. If "Highlight Reconstruction" does not work, mostly RAW White Level is set wrong and has to be corrected (lowered).

## 4.2 Cut In & Cut Out
This range of the clip will be played back and exported only.

## 4.3 Processing
### Exposure & Contrast
Correct the exposure in EV and adjust the contrast.
### White Balance (Temperature and Tint)
The white balance can be adjusted manually using the two sliders, or using the picker. When using the picker, use the button in the right of the pipette button, to toggle between "grey" and "skin". Picking on grey adjusts the white balance on uncolored areas, picking on skin adjusts white balance on human skin.
### Clarity
The Clarity slider is useful, when it comes to give your images extra punch and impact, or to give it a dreamy look.
### Saturation
Adjust the saturation intensity of all colors.
### Vibrance
Adjust the saturation in dependency, how saturated colors are already.
### Curve (Dark/Light Strength/Range)
Adjust "how black black" and "how white white is".
### Lighten
Lightens the picture, specially dark parts.
### Highlight Reconstruction
Remove pink highlights. 

_Note 1: if it does not work, mostly RAW White Level is set wrong._

_Note 2: for dual iso clips, pink highlights can not always be detected._

### Highlights
Analyses and adjusts the highlights using a blurred mask.
### Shadows 
Analyses and adjusts the shadows using a blurred mask.
### Gradation Curves
Adjust gradation curves independently for Y, R, G, B.

## 4.4 Profile
### Profile Preset
Quick setup for the following parameters.

### Tonemap Function
After the initial three stages of processing: white balance, gamut conversion and exposure, the data is still linear and unclipped, at this point MLV App applies the selected "tonemapping function". This could be any function you want, it could be an actual tonemapping function like Reinhard, which rolls off the highlights smoothly but still keeps a "linear" intention, it could be a transfer/gamma function such as those defined by Rec709 or sRGB, or it could even be a LOG transfer function. The tonemapping functions are offered as presets, but you could add anything you want in the source code of MLV App.

### Processing Gamut
Defines, which colour gamut MLV App will convert camera data to. It is simply choosing an RGB colour space except without a transfer function (sometimes called gamma). Only the primaries. This parameter is disabled, if camera matrix is set to "Don't Use Camera Matrix".

### Gamma
A numerical value defining gamma as a power. Applied to the image after the tonemapping function. If the tonemapping function already did "gamma", for example the rec709 function, gamma should be 1.0 if you want to stick to rec709 standard strictly. However I would not recommend anyone tries to follow the rec709 standard exactly, it clips really ugly. Much better to select Reinhard as tonemapping function, for smooth highlight rolloff, then approximate the rec709 transfer function on top of that, with a gamma value of 2.0.

### Allow Creative Adjustment
Disable this checkbox, to get a correct transformation. Enable this checkbox, to change the look of the footage with curve tools and other parameters.

### Camera Matrix
- Don't Use Camera Matrix: camera's native RGB channels are interpreted as rec709 primaries, and white balance is done in those colour channels - it is not recommended for accuracy, also different cameras will not match.
- Use Camera Matrix: camera colours are converted to MLV App's processing gamut accurately using camera specific matrix, and white balance is done in LMS colour space (where the R, G and B channels imitate eye colour cells), which should preserve colour constancy better.
- Uncolorscience Fix: Same as use camera matrix, except the white balance is not done in LMS gamut, instead it is one that @Danne came up with by tweaking matrix values, it helps reduce blue clipping at lower colour temperatures (2000-3000K), but should not be used if there aren't any clipping problems, as it can and will affect colour quality or accuracy. This mode will be removed when BetterProcessing branch is complete (it should fix the clipping issues). 

### Cyan Highlight Fix
Use this, if the highlights are clipped and got cyan.

## 4.5 Details
### Chroma Separation
This enables also Chroma Blur Radius. If disabled, "Sharpen" will sharpen all channels. If enabled, "Sharpen" will sharpen luminance channel only.
### Sharpen 
Sharpen the image. _Note: see also Chroma Separation._ Use the Masking slider, to apply sharpen on edges only (slider full right).
### Chroma Blur Radius
Blur the chroma channels using the given pixel radius. This is useful to remove color noise, false color artifacts, ...
### Denoiser (2D median)
This is a very simple 2D median denoiser. Window size and Strength can be adjusted.
### Denoiser RBF
This is a denoiser which works via recursive bilateral filtering. MLVApp separates the filter to luma and chroma. The filter radius can be defined.
### Grain
Use the grain strength slider to add some very simple generated film grain. Use the grain luma weight slider to apply more grain to highlights and less grain to shadows.

## 4.6 HSL (Hue Saturation Luminance)
### Hue vs. Hue
Adjust the color in relation to color. For example: make yellow more green (+) or red (-).
### Hue vs. Saturation
Adjust saturation in relation to color. For example: make blue -> grey (-), but red -> red (+).
### Hue vs. Luminance
Adjust luminance in relation to color. For example: make blue darker (-), but red brighter (+).
### Luminance vs. Saturation
Adjust saturation in relation to luminance. For example: desaturate shadows (- on the left).

## 4.7 Toning
Select a hue and a strength. This simulates a hardware color filter.

## 4.8 Linear Gradient
This set of parameters offers a kind of graduated ND filter. Additionally to exposure, contrast can be adjusted as well. 

The position and length of the filter can be drawn on the picture using the pen button. Hovering on the lines on the picture, marks the lines yellow. Clicking an the marked lines makes it possible to adjust the position of the filter.

![bildschirmfoto 2018-08-29 um 12 45 19](https://user-images.githubusercontent.com/30245296/44783071-7fee6800-ab89-11e8-87c9-4cf1654cc1ff.png)

Hide the lines by collapsing the "Linear Gradient" group box.

## 4.9 LUT
Enable and select a 1D/3D .cube LookUpTable. 

## 4.10 Filter
Enable, select, and adjust Strength of a predefined picture look.

## 4.11 Lens Correction
### Vignette
Use strength slider to correct existing vignettes in your footage (-> positive strength) or as vignette effect (->negative strength). The radius slider defines the area starting from the middle, which rests untouched. The shape slider can be used to change the shape of the vignette between circle and oval.

### CA Correction Red / Blue
These two sliders shift the RAW channels with the goal to correct CAs. 

### CA Desaturate / Radius
The CA threshold slider should be setup to the most possible left value where CAs disappear. This should happen mostly between 85..95, but might be different from clip to clip. Radius slider can be used for large CAs. Here values between 1..5 are mostly best. This feature works on debayered RGB data.

## 4.12 Transformation
### Width Stretch
When using anamorph lenses, the stretch factor can be adjusted here.

### Height Stretch
Wrong height ratio can be corrected here, when using pixel binning and skipping. 
_Note: if metadata exists, MLV App adjusts this parameter automatically._

### Final resolution
A grey label shows the resulting final resolution of your clip.

### Upside Down
This option turns the picture by 180°.

### ffmpeg vid.stab
Vid.stab can be used to stabilize shaky footage. Therefor the export codec must be H.264! The function of the parameters is described on ffmpeg and vid.stab pages.

# 5. Processing pipeline
Almost everything in processing is done through 65535-long lookup tables for more speed than using actual calculations (and quite badly organized in my opinion, all the arrays[65536] in the processing object are look up tables.

This use of 16 bit integers only causes a huge amount of difficulties with not clipping things, and is why developing new features like highlights and shadows got difficult (also why I did it wrong - did not want to clip stuff - more on this later). However all the processing features I created never ever clipped anything [1], so it's the same result as if it was done in floats... just more difficult to program new features.

1. well, almost - information could still be lost if no tonemapping enabled, exposure increased followed by saturation reduction. There are probably a few other minor ways to lose some information.

The intention of these methods was to make it run quick, and I remember at the very start (back in early 2017), I could get one frame processed in 40ms on one thread. Not sure if it was ever that fast by the time it got a GUI.


## Processing a frame

When changing the parameters exposure, temperature, dark/light strength/range, lighten and profile, in background some matrices were created and precalculated. So rendering the frame can be faster, because only the matrices have to be applied.

#### start of processing
`applyProcessingObject()`

1. shadows and highlights... (just remembered there is actually a big problem in the implementation)
Done on debayered raw image before black/white level correction and exposure (this is the problem)

`applyProcessingObject()` calls `apply_processing_object()` split in to threads

2. Black and white level correction (look up table)
3. Matrix (does white balance, no camera matrix stuff) - there are some variables to realize contrast and clarity. This work exactly like highlights/shadows but:
- contrast: combines shadows(-)/highlights(+) with no blurred picture
- clarity: combines contrast(+) and shadows(+)/highlights(-)
4. Gamma through lookup table, gamma look up table also has exposure and tonemap function applied in it all in one go (so highlight data won't get clipped before tonemapping)
5. Highlight reconstruction done same time as the matrix. That works by reconstructing the green channel at the point where it was clipped. 
For dual iso clips, the information of highest_green (input for reconstruction) gets lost on dual iso stitching, and is different in each frame. In the end it seems like there is a gaussian curve around a peak (which may be there, may be not, sometimes it is small, sometimes it is high). That is why an algorithm was implemented, which trys to find this peak, if there is one.
Starting from full 16bit (65535) and searching all local maxima, a maxima which is bigger than a limit is searched. If the maxima become bigger than a smaller limit, green signal was found (no peak found -> no clipped green). This algorithm has to run for each frame...
6. For the linear gradient a second layer is calculated, using a modified copy of the matrices. Only the visible part is calculated, for speed reasons. Using a mask the gradient layer is applied on the main picture.
7. Saturation using some weird algorithm Ilia came up with that seemed quick, also using strange lookup tables. Vibrance works exactly like saturation, but calculates RGB to (H)S(V) (S channel only) to be able to set saturation in dependency to saturation already being there. The less saturation there was before, the more saturation will be after applying vibrance.
8. Toning
9. Contrast look up table
10. LUT applied
11. neural network filter applied

`apply_processing_object()` returns to `applyProcessingObject()`. Following tasks done with openMP

2. Denoise
3. if enabled, conversion to ycbcr through some lookup tables
4. Sharpening, on all channels if rgb, or on just Y channel if ycbcr
5. if chroma blur enabled and in ycbcr, cb and cr channels are blurred
6. convert back to rgb from ycbcr
7. Grain

# 6. Errors and Fixes

## blockSize '0' file corrupted

A MLV file consists of blocks. Each block has a header information, containing the size of the block. If the camera remains out of memory while recording, it might fill the MLV file with many "00" bytes. The file is not readable starting from this point. However the data recorded before this point can be rescued. Thanks to @GhervasaCristian for creating a fix script and cmd app:

https://github.com/GhervasaCristian/MLV_Fixes