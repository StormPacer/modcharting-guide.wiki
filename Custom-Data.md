# Custom Data
Noodle Extensions/Heck use custom data in the map file JSON to store the information about the effects. 

Remember the note from before? I think it'd be pretty funny if we made the note tall and skinny, let's look at how we'd do that using heck/noodle.

```json
{
    "b": 10.0,
    "x": 1,
    "y": 0,
    "c": 0,
    "d": 1,
    "a": 0,
    "customData": {
        "scale": [0.5, 4, 0.5],
        "track": "NoteTrack"
    }
}
```

YEP, that's it. Now you may have noticed that there are curly brackets after `customData`. Properties can have a sub set of properties and that can go on forever. We use these types of properties when we want to group multiple properties under one property. 

We just made a tall and skinny note using noodle and gave it a track "NoteTrack", which I will explain what that means later. If you want to try doing it yourself, I've already prepared a map file for you. You can click [here]() to download it.

I've already set the Noodle Extensions requirement. But if you ever need to write one yourself. You just need to write a requirement to the difficulty in the `Info.dat` file. You can see how to do it in the files that you downloaded.

Now, if you want to add customData to the note, we'll start simple. Open the map in [Chromapper](https://cm.topc.at/dl) and open the Expert+ difficulty. Select the first note that you see and press `N` on your keyboard. A window called "node editor" will pop up with the note data inside of it. To make the note tall and skinny, you just need to add the customData and scale inside of it. Save the map and head in game to check it out!

>[!IMPORTANT]
> Don't forget about the rules of JSON that we talked about!

Well, that's basically how noodle and heck work. You add customData at the end of an object to make it do funny stuff. Now another thing that needs explaining are `customEvents`. So why not just go straight to that?