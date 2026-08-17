# Use

This is an xml that defines the animation commands for a given action. The XML lives at `Build/Assets/<Skin>/<Skin>-proteinAnimations.xml`.

The root tag is `<ProteinAnimations>` and surrounds the entire list. Each animation is defined as a `ProteinAnimation`.

A `ProteinAnimation` contains:
* `name` (required)
    * Internal name of the action this animation corresponds to
    * All names MUST be unique (no duplicates)
    * Must EXACTLY match the actions provided in `<Skin>-proteinLogic.xml`
* `resultText` (optional)
    * The text that is displayed to the user when this action executes
    * Does NOT need to be unique (different actions can have the same result text)
    * If absent, `name` will be used as the result instead (with title case applied)
* Commands (required)
    * At this point, each of the commands can be defined
    * See Animation Commands header for more info

# Animation Commands

To define a new command, create a start and end tag with the name of the command. In between those tags, you can define all the fields you want that command to have. Every command and its parameters can be found below. You can have as many commands in an animation as you want and they will execute sequentially when the animation is executed.

## Points of Interest

As a brief aside before we talk about commands, there is a list of 'Points of Interest' (PoI) that some commands reference. These are points that can be moved with the alignment tool and provides an arbitrary position and rotation for the animation system. At the moment, new PoIs must be defined in Unity and the application needs to be rebuilt. Here is what is defined right now:
* `ProteinWinSpot` - Where the protein moves to so that the keys fit properly
* `BounceSpot` - a point right on the edge of the the confirmation site that the protein bounces off of for the bounce animation

## Time Curves

Another aside: every command that takes some amount of time also has a time curve associated with it. This can define how you want the timed action to ease in/out. See [this cool website](https://easings.net/) to learn more about easing curves! Right now, these are supported:
* `Linear`
* `SmoothStep`
* `EaseInCubic`
* `EaseOutCubic`
Default curve is `SmoothStep`.

## MoveProteinToTargetCommand

Move the protein to a PoI.
* `commandLength` - Length of command in seconds
* `timeCurve` - easing function (see #Time Curves)
* `target` - name of the PoI to move to (see #Points of Interest)

## OrientToAngleCommand

Rotates protein to a given angle.
* `commandLength` - Length of command in seconds
* `timeCurve` - easing function (see #Time Curves)
* `angle` - angle to orient to
* `unclamped` (optional) - if false, the angle will be clamped to a [0, 360) range. Default is false.
* `useArgAngle` (optional) - if true, the given angle is ignored and instead the angle of the highest priority protein piece is used. Default is false.

## MoveProteinToRandomTransformCommand

Moves the protein to a random position. The random position is based on the forward direction of the target PoI.
* `commandLength` - Length of command in seconds
* `timeCurve` - easing function (see #Time Curves)
* `target` - name of the PoI to be the starting position and rotation (see #Points of Interest)
* `directionRange` - how much the random position should deviate from the PoI's forward direction (in degrees)
* `forwardRange` - how much the protein's angle should deviate from the protein's original angle (in degrees)
* `minDistance` - minimum distance the random position should be from the PoI (in Unity units)
* `maxDistance` - maximum distance the random position should be from the PoI (in Unity units)

## MoveProteinToTargetButBreakInRangeCommand

Identical to `MoveProteinToTargetCommand` but the command will immediately stop when the protein is in range of the target PoI. Note: the rest of the animation will still run. It is just this command that ends.
* `commandLength` - Length of command in seconds
* `timeCurve` - easing function (see #Time Curves)
* `target` - name of the PoI to move to (see #Points of Interest)
* `point` - name of the PoI to measure the distance to
* `range` - the distance that will trigger the break (in Unity units)

## WaitCommand

Waits for given time in seconds.
* `waitLength` - length of wait (in seconds)

## ResetCommand

Resets the protein pieces.

# Example!

```<?xml version="1.0"?>
<ProteinAnimations xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <ProteinAnimation>
        <name>win</name>
        <resultText>Success!</resultText>
        <MoveProteinToTargetCommand>
            <commandLength>0.75</commandLength>
            <timeCurve>SmoothStep</timeCurve>
            <target>ProteinWinSpot</target>
        </MoveProteinToTargetCommand>
    </ProteinAnimation>
    
    <ProteinAnimation>
        <name>kill</name>
        <resultText>Cell Death</resultText>
        <MoveProteinToTargetCommand>
            <commandLength>0.75</commandLength>
            <timeCurve>EaseInCubic</timeCurve>
            <target>ProteinWinSpot</target>
        </MoveProteinToTargetCommand>
    </ProteinAnimation>
    
    <ProteinAnimation>
        <name>separate</name>
        <OrientToAngleCommand>
            <commandLength>2</commandLength>
            <timeCurve>EaseInCubic</timeCurve>
            <angle>1440</angle>
            <unclamped>true</unclamped>
        </OrientToAngleCommand>
        <ResetCommand/>
    </ProteinAnimation>
    
    <ProteinAnimation>
        <name>bounce</name>
        <resultText>Try Again...</resultText>
        <MoveProteinToTargetButBreakInRangeCommand>
            <commandLength>0.75</commandLength>
            <timeCurve>SmoothStep</timeCurve>
            <target>ProteinWinSpot</target>
            <point>BounceSpot</point>
            <range>230</range>
        </MoveProteinToTargetButBreakInRangeCommand>
        <MoveProteinToRandomTransformCommand>
            <commandLength>0.75</commandLength>
            <timeCurve>EaseOutCubic</timeCurve>
            <target>BounceSpot</target>
            <directionRange>45</directionRange>
            <forwardRange>360</forwardRange>
            <minDistance>100</minDistance>
            <maxDistance>200</maxDistance>
        </MoveProteinToRandomTransformCommand>
    </ProteinAnimation>
    
    <ProteinAnimation>
        <name>fail</name>
        <resultText>Try Again...</resultText>
        <MoveProteinToTargetButBreakInRangeCommand>
            <commandLength>0.75</commandLength>
            <timeCurve>SmoothStep</timeCurve>
            <target>ProteinWinSpot</target>
            <point>BounceSpot</point>
            <range>230</range>
        </MoveProteinToTargetButBreakInRangeCommand>
        <MoveProteinToRandomTransformCommand>
            <commandLength>0.75</commandLength>
            <timeCurve>EaseOutCubic</timeCurve>
            <target>BounceSpot</target>
            <directionRange>45</directionRange>
            <forwardRange>360</forwardRange>
            <minDistance>100</minDistance>
            <maxDistance>200</maxDistance>
        </MoveProteinToRandomTransformCommand>
    </ProteinAnimation>
</ProteinAnimations>