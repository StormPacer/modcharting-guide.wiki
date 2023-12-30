# What even is JSON?

You can think of JSON kinda like a text file that tells the program (in this
case Beat Saber) tons of information it needs to know about.

The basic unit of a JSON file is an "object" and each object has it's own
"properties" that describe it. But me telling you all this doesn't really tell
you much does it, let's look at an example straight from Beat Saber!

```json
{
    "b": 10.0,
    "x": 1,
    "y": 0,
    "c": 0,
    "d": 1,
    "a": 0
}
```

This right here is an example object of a note in Beat Saber. I know this might look super daunting but don't be discouraged. I'll explain it.

So remember when I said that a basic unit of a JSON file is an object? An object is written in between the curly brackets ( `{ }` ). So what you see above right now is an object in a biiiiig JSON file. Now all of those letters that you see are called properties. They can be named anything, but here Beat Saber went with singular letters that each represent something.

All properties need to be surrounded by quotes ( `" "` ), have a value after them and need to be separated by a colon ( `:` ). And crucially, they need a comma ( `,` ) at the end if they're not the last property. You'll probably understand them better if I explain them.

So "b" in here stands for the beat that the note is on, "x" for it's X coordinate, "y" for it's Y coordinate, "c" for it's color (0 = red, 1 = blue), "d" for the direction it's facing (1 - 8) and lastly "a" for the angle offset. All of these properties together make an object, a note in this case.

This is how all of the objects in Beat Saber look (with different properties of course). But if you grasp the concept of a JSON object, that's great, you've basically learned half of noodle already 👏.

Now, here's a small task for you. Point out what's wrong with this object. This is an example of a wall object in Beat Saber, but I think I messed it up a bit, I can't figure it out, can you help me? Use the knowledge from before to solve it.

```
{

    "b": 10.0,
    "x" 1,
    "y": 0,
    d: 5.0,
    "w": 1
    "h": 3
}
```

<details> 
<summary>If you've got your answer, you can reveal the solution by clicking on this text. </summary>

```json
 {
     "b": 10.0,
     "x": 1,
     "y": 0,
     "d": 5.0,
     "w": 1,
     "h": 3
 }
```
So, what exactly was wrong here?

The first mistake was the fact that the "x" property didn't have a colon behind it.

The second mistake was that the property "d" wasn't surrounded by quotes.

And the last mistake was the property "w" not having a comma behind it.
</details>

If I also explain the properties of the wall object:

- b - The beat that the wall starts on
- x - X coordinate of the wall
- y - Y coordinate of the wall
- d - Duration of the wall in beats
- w - Width of the wall
- h - Height of the wall

>[!WARNING]
> If you don't understand this clearly, shoot me a DM on discord before moving on, this is a
> crucial part to learning how to noodle!

If you want to learn more about the Beat Saber map format itself, consult the [BSMG Wiki](https://bsmg.wiki/mapping/difficulty-format-v3.html).