# FAST File Structure

`config.xml` defines the 'skin' to use. I'll be referring to whatever this value is set to as `<Skin>`. All assets for a given skin will live in `Build/Assets/<Skin>/`. The main settings file is in that folder and is named `<Skin>-settings.xml`. Among the many things this file defines is the supported languages. For every language supported, there must be a corresponding folder. i.e. if 'EN' is supported then there must be an 'EN' folder in the same folder as the settings xml. There is also a 'Shared' folder that contains assets that are shared across languages. Most, if not all, assets live in this shared folder for this project.

# Not-Protein-Piece Assets

All these live in `Build/Assets/<Skin>/Shared/`. They can simply be swapped out as long as they have the correct name.

## Background

The image for the background is `cellBackground.png` (case sensitive). In Unity, this is a raw image with the dimensions of 1500x725. Ideally, the background image has the same aspect ratio (2.07:1). The image will stretch to fill this size.

## Confirmation Site

The image for the confirmation site is `confirmationSite.png` (case sensitive). The image will be stretched to fit the in-game size of the confirmation site. This size (and therefore aspect ratio) can be changed via the Alignment Tool. Expect to adjust the size and position of the confirmation site as well as the positions of each of the Points of Interest.

## Protein Base

The image for the protein base is `proteinBase.png` (case sensitive). This image should be square (1:1 aspect ratio) and can be resized in-game via the Alignment Tool.

## Ribosome

The image for the ribosome base is `ribosome.png` (case sensitive). The image will be stretched to fit the in-game size of the ribosome. This size (and therefore aspect ratio) can be changed via the Alignment Tool.

# Protein Piece Assets

This part gets a bit more complicated. There are several files that all need to agree for a new protein piece to be created. We will roughly be doing:
* Create asset
* Upload protein piece image asset
* Update `<Skin>-proteinLogic.xml`
* If new animation is needed, Update `<Skin>-proteinAnimations.xml`

## Create asset

Every protein piece asset MUST be square. The center of the image will be where the protein base will be so the pieces should be offset by however much you want the protein base to fill up. All assets should also be facing towards the right. The assets will be rotated in-game. Example (NOTE the protein pieces should have transparent backgrounds. This has a white background to show how offset it is):

<img width="400" height="400" alt="Example Protein Piece" src="https://github.com/user-attachments/assets/1fd70f08-c5d5-4e73-97d2-573fc5fa4c9e" />

### Export from Powerpoint

Powerpoint is a pretty good tool for this! Here is how to make sure all the above requirements are met:

1. **Make slides square:** Design > Slide Size > Custom Slide Size and set width and height to same value.
2. **Copy and paste** protein base to <ins>the center</ins> of every slide so you can line up every piece properly.
    * The size of the protein base can be adjusted in-game so do whatever you want for the size! As long as every slide is the same.
3. **Create** your beautiful piece! Be sure the piece is facing to the right and lines up nicely with the protein base.
3. **Create an invisible square** that fills the entire slide and send it to the back. This will be used to ensure the exported image is a square with a transparent background.
4. **Group** your asset and the invisible square.
4. **Delete** the protein base from the slide.
5. **Right click** and click **'Save as Picture...'** and save to wherever your heart desires (remember the file name is important!)

## Upload asset

This is the easy part! Add your new asset to the 'Protein Shapes' folder (Note: it doesn't have to be in that folder but should be for organizational sake). Take note of the image file name -- we will need it for the next step.

## Update Protein Logic

The application now needs some information about this new protein piece. See [the Protein Logic page](https://github.com/mosboston/PACE-HHL-YoRevGenetics/wiki/Protein-Logic) for more details. As a basic run down, we will need:
* `pieceName` - MUST be exactly the same as the image file name
* `markerID` - Which ID marker is used for this piece
* `blockType` - MUST be 'IF', 'ELSE', or 'NESTED'
* maybe `action` - Take note of the action name -- we will need it for the next step
* maybe `angle` - Angle that this 
* optionally `imageLayer` - Higher image layers will render on top of lower image layers
* optionally `color` - For debugging purposes.

### Get Angle from Powerpoint

You can use Powerpoint to make sure all protein pieces have angles that work with all other pieces.

1. **Create** a new slide and paste in all protein pieces as well as the protein base.
2. **Rotate and Position** every protein piece as you wish.
3. **Right click** and select **'Size and Position...'** to open the format picture menu
4. **Take note** of the rotation in this menu.
    * **IMPORTANT!!** Powerpoint and Unity disagree which direction rotating by a positive angle is. This means the angle to put into the `proteinLogic.xml` is actually `360 - powerPointAngle`.
    * Also note that 0 degrees might not correspond to facing to the right so you may need to adjust the angle more. Good luck!

## Update Protein Animations (if needed)

A given animation can be used by as many protein pieces as you want, but if you want a new animation then you need to add it to `proteinAnimations.xml`. For more details on how to do this, see [the Protein Animations page](https://github.com/mosboston/PACE-HHL-YoRevGenetics/wiki/Protein-Animations).