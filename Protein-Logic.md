# Use

This is an xml that contains data for every protein piece you want the application to use. The XML lives at `Build/Assets/<Skin>/<Skin>-proteinLogic.xml`.

Each piece is defined as a `ProteinLogicBlock` in a list. The order of this list determines the priority of that piece's action. The action that is executed is whichever piece is highest in the list that is a part of a given protein. All other actions are ignored. If there is no action associated with all the pieces of a protein, the `defaultAction` as defined in `<Skin>-settings.xml` (which lives next to `<Skin>-proteinLogic.xml`).

# Formatting

I will assume you know basic xml formatting. If you don't, check out [this link](https://www.w3schools.com/xml/xml_whatis.asp)!

The root tag is `<ProteinLogic>` and surrounds the entire list. Each element of the list is a `<ProteinLogicBlock>`. Every tag and field for a protein logic block is defined below.

## Protein Logic Block

Each logic block has these fields you can set:
* `pieceName` (required)
    * String for the piece's name
    * This should EXACTLY match the names for the protein shape image file names (case-sensitive)
* `markerID` (required)
    * Defines which marker corresponds to this piece
    * [Marker PDF](https://github.com/user-attachments/files/31151343/markers-4x4-1in.pdf)
* `blockType` (required)
    * `IF` - basic action (i.e. `<action>separate</action>`)
    * `NESTED` - Nested if action (i.e. `<action>IF GG_Umbrella THEN fail ELSE win</action>`)
    * `ELSE` - ignore action field
* `action` (sometimes required)
    * What action should be executed as defined in `<Skin>-proteinAnimations.xml` if this piece is the highest priority
    * Optional when `blockType` is `ELSE`, otherwise required
* `angle` (optional)
    * Tells the application how much that piece should be rotated on the protein
    * If left out, the angle will be considered 'null' for that peice
* `imageLayer` (optional)
    * Higher layers will render on top of lower layers
    * Default layer is 0 and layers can be negative
* `color` (optional)
    * debug color that colors the markers to make it easier to tell them apart
    * Can largely be ignored

## Example!

```<?xml version="1.0"?>
<ProteinLogic xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <ProteinLogicBlock>
		<markerID>0</markerID>
        <blockType>IF</blockType>
        <pieceName>GG_Denature</pieceName>
        <action>separate</action>
        <color>
            <r>1</r>
            <g>1</g>
            <b>0</b>
            <a>1</a>
        </color>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>1</markerID>
        <blockType>IF</blockType>
        <pieceName>GG_Sword</pieceName>
        <action>kill</action>
        <angle>302</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>2</markerID>
        <blockType>IF</blockType>
        <pieceName>GG_Bubble</pieceName>
        <action>bounce</action>
        <color>
            <r>0.5</r>
            <g>0.5</g>
            <b>1</b>
            <a>1</a>
        </color>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>3</markerID>
        <blockType>NESTED</blockType>
        <pieceName>GG_Key</pieceName>
        <action>IF GG_Umbrella THEN fail ELSE win</action>
        <angle>206</angle>
		<markerID>0</markerID>
        <color>
            <r>0</r>
            <g>1</g>
            <b>1</b>
            <a>1</a>
        </color>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>4</markerID>
        <blockType>IF</blockType>
        <pieceName>GG_Trikey</pieceName>
        <action>win</action>
        <angle>0</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>7</markerID>
        <blockType>IF</blockType>
        <pieceName>GG_Umbrella</pieceName>
	<action>fail</action>
        <angle>180</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>5</markerID>
        <blockType>NESTED</blockType>
        <pieceName>GG_Halfkey_Square</pieceName>
        <action>IF circle THEN win ELSE fail</action>
        <angle>153</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>6</markerID>
        <blockType>IF</blockType>
        <pieceName>GG_Halfkey_Circle</pieceName>
        <action>fail</action>
        <angle>153</angle>
    </ProteinLogicBlock>
    
    <ProteinLogicBlock>
		<markerID>8</markerID>
        <blockType>ELSE</blockType>
        <pieceName>GG_Legs</pieceName>
        <angle>90</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>9</markerID>
        <blockType>ELSE</blockType>
        <pieceName>GG_Tail</pieceName>
        <angle>45</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>10</markerID>
        <blockType>ELSE</blockType>
        <pieceName>GG_Wrongshape</pieceName>
        <angle>90</angle>
    </ProteinLogicBlock>
    <ProteinLogicBlock>
		<markerID>11</markerID>
        <blockType>ELSE</blockType>
        <pieceName>GG_Key_Flipped</pieceName>
        <angle>244</angle>
    </ProteinLogicBlock>
</ProteinLogic>
