# FAST File Structure

`config.xml` defines the 'skin' to use. I'll be referring to whatever this value is set to as `<Skin>`. All assets for a given skin will live in `Build/Assets/<Skin>/`. The main settings file is in that folder and is named `<Skin>-settings.xml`. Among the many things this file defines is the supported languages. For every language supported, there must be a corresponding folder. i.e. if 'EN' is supported then there must be an 'EN' folder in the same folder as the settings xml. There is also a 'Shared' folder that contains assets that are shared across languages. Most, if not all, assets live in this shared folder for this project.

# Not Protein Piece Assets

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
* Upload protein piece image asset
* Update `<Skin>-proteinLogic.xml`
* If new animation is needed, Update `<Skin>-proteinAnimations.xml`

## Upload asset

This is the easy part! Add your new asset to the 'Protein Shapes' folder (Note: it doesn't have to be in that folder but should be for organizational sake). Take note of the image file name -- we will need it for the next step.

## Update Protein Logic

The application now needs some information about this new protein piece