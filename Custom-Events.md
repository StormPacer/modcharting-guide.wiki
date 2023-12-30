# About custom events

Custom events are the bread and butter of Heck! They allow you to do cool stuff with objects in the game.

But before going on to them, we'll need to go over the custom data in a Beat Saber map. I know I've talked about custom data in the previous section but this one is a tiny bit different!

## Custom Data

Custom data in a map starts at the beginning of a file.

```json
{
    "version": "3.3.0",
    "..."
    "customData": {
        "environment": [],
        "fakeNotes": [],
        "customEvents": [],
        "pointDefinitions": [],
        "materials": {},
    }
}
```

Here is the difficulty file with customData and all the possible objects and arrays (lists) under it. This part will focus on customEvents, but if you want to learn about all the other properties you can click [here]().

##

Ok now that we know what difficulty customData consists of, let's move onto how custom events are even structured. Here is an example of a custom event.

```json
{
    "b": 11,
    "t": "AnimateTrack",
    "d": {
        "track": "Notes",
        "duration": 10,
        "offsetPosition": [
            [0, 0, 0, 0],
            [0, 1, 0, 0.5],
            [0, 0, 0, 1]
        ],
        "scale": [
            [1, 1, 1, 0],
            [0.8, 0.8, 0.8, 0.5],
            [1, 1, 1, 1]
        ]
    }
}
```

Alright, now I know this might look **SUPER** confusing but let me explain what you're looking at.

- b - The beat that the event should happen at.
- t - The type of event (I'll get back to this later).
- d - All the data that goes under an event.
- track - The track that should be affected (I'll get back to this later).
- duration - How long the event should last for.
- offsetPosition - How much should the track be offset by on an XYZ axis. (Explained in animation properties)
- scale - How large should the objects on a track be on an XYZ axis. (Explained in animation properties)

And now you see why we had to go over custom data and the map format before coming here. We won't be doing custom events in chromapper, because they're annoying to do in there. I'll first go over all the different types of custom events and animation properties and then we can move onto scripting! Woo hoo!