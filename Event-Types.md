# Custom Event Types

There are currently 5 different custom events.

Events that only require heck:
- AnimateTrack
- AssignPathAnimation

Events that require Noodle Extensions:
- AssignTrackParent
- AssignPlayerToTrack

Events that require Chroma:
- AnimateComponent

Additionally, we'll look into `PointDefinitions`.

Let's look at all of them!

## Before going further

Alright, now we get into a bit trickier stuff. You'll first need to learn about `tracks` and `time` before moving on.

### Tracks

A track is a custom data property of any object. It groups objects together and provides a way to animate all of them at once. You could think of it like this: A track is a glass, all of the objects are water. If you move the glass of water, the water will move with the glass. That's the basics of a track. Now that we have that concept down, let's go on to the FUN part of noodle!

### Time

Every animation property has some numbers that dictate what it does. The last number is always the time of the animation point. Let's look at an example:

```json
"scale": [[1, 1, 1, 0], [1.5, 1.5, 1.5, 0.5], [1, 1, 1, 1]]
```

Alright, so here we have the scale animation property. Each scale point takes 4 numbers. X, Y, Z and the time. We're interested in that last property "time" here.

#### Time in AnimateTrack

Time in AnimateTrack represents at which point in the animate track something happens. Let's say that our AnimateTrack lasts for 15 beats and starts at beat 5. Time 0 will mean that the point happens at beat 5, point 0.5 will mean that the point happens at beat 12.5 (Half of the duration + the start beat) and time 1 will happend at beat 20 (The whole duration + start beat).

#### Time in AssignPathAnimation

Time here corresponds to the object's lifetime. So time 0 will mean when the object is created, time 0.5 means when the object is on the player's spot and 1 when the game deletes (culls) the object out of existence.

## AnimateTrack

AnimateTrack is the most basic, and the most used custom event in modcharting. We've already went over the structure of an animate track on the previous page. So I'll just link the resources to finding out all of the stuff you can animate! You can find all of that right [here](https://github.com/Aeroluna/Heck/wiki/Animation#track-properties).

And also an example of an animate track from the Heck wiki:

![AnimateTrack gif](https://github.com/Aeroluna/Heck/wiki/media/PositionAnimateTrack1.gif)

## AssignPathAnimation

AssignPathAnimation sets an animation to a group of objects on the same track over their lifetime. 0 meaning when the object is created, 0.5 when the object is where the player is standing and 1 when the object is destroyed (culled).

It looks like this:

```json
{
    "b": 11,
    "t": "AssignPathAnimation",
    "d": {
        "track": "PathTrack",
        "duration": 10,
        "offsetPosition": [[0, 2, 0, 0], [0, 0, 0, 0.4]]
    }
}
```

Let's explain what all of this does:
- b - The beat that the PathAnimation should start taking effect at.
- t - The type of event (AssignPathAnimation in this case).
- d - All of the data of the PathAnimation
- track - The track that we're assigning that PathAnimation to
- duration - For how long should the PathAnimation take effect.
- offsetPosition - We're offseting position here. We're making the objects spawn 2 units higher, and make them glide down back to their place a bit before the player (time 0.4).

And that's how a path animation works, the heck wiki has a great visual example of a PathAnimation.

![PathAnimation gif](https://github.com/Aeroluna/Heck/wiki/media/PositionAssignPath.gif)

## AssignTrackParent
Ok, so here we can group multiple tracks (children tracks) into one track (parent track). You can imagine this as putting all the glasses of water on a plate and then moving that plate around. When the plate moves, so do all the glasses of water, and the water in them.

Let's look at an example of this:

```json
{
    "b": 0,
    "t": "AssignTrackParent",
    "d": {
        "childrenTracks": ["Track1", "Track2", "Track3"],
        "parentTrack": "Track123"
    }
}
```

Ok so what we're doing here:
- b - The beat when the parent should be assigned.
- t - The type of event (AssignTrackParent in this case).
- d - The data of the event.
- childrenTracks - An array (list) of all the tracks that we want to assign to one track.
- parentTrack - The track that's gonna contain all the other tracks.

## AssignPlayerToTrack

>[!CAUTION]
> Use this only if you know what you're doing. You can make
> the player feel extremely sick or make your map unplayable by
> using this incorrectly!!!

You can also assign the player (or their different components) to a track. You can separately assign their head, left saber and right saber or everything together.

Let's look at an example:

```json
{
    "b": 0,
    "t": "AssignPlayerToTrack",
    "d": {
        "track": "SaberTrack",
        "target": "LeftHand"
    }
}
```

- b - The beat when we want to assign the player to a track.
- t - The type of event (AssignPlayerToTrack in this case).
- d - The data of the event.
- track - The track that we're assigning the player to.
- target (optional, without this it assigns all the parts to a track) - What we want to assign to a track, here I chose the left saber.

The targets are: `Root`, `Head`, `LeftHand`, `RightHand`

And now we can animate this track like any other.

## AnimateComponent
This custom event animates the different [components](https://github.com/Aeroluna/Heck/wiki/Environment/#Components).

Let's look at an example:

```json
{
    "b": 0,
    "t": "AnimateComponent",
    "d": {
        "track": "FogTrack",
        "duration": 10,
        "BloomFogEnvironment": {
            "startY": [[10, 0], [-10, 1]]
        }
    }
}
```

- b - The beat that the AnimateComponent should start on.
- t - The type of event (AnimateComponent in this case).
- d - The data of the event.
- track - The track that we're animating.
- duration - For how long the animation should last.
- BloomFogEnvironment - The component we're targeting.
- startY - The property of the component that we're animating.

## PointDefinitions
PointDefinitions are named "values" for different animations. You can store animation points in them and then name them for later use. Let's look at how a PointDefinition looks like and how It'd be used. 

>[!IMPORTANT]
> Point definitions go in their own category called pointDefinitions!!!

```json
{
    "FloatDown": [[0, 2, 0, 0], [0, 0, 0, 0.4]]
}
```

This is an example, now let's use it!

```json
{
    "b": 11,
    "t": "AssignPathAnimation",
    "d": {
        "track": "PathTrack",
        "duration": 10,
        "offsetPosition": "FloatDown"
    }
}
```

Yup, we just replaced the array of numbers with just some text! Now, this is only recommended if you're going to reuse the same points multiple times, otherwise you're wasting your time making this.