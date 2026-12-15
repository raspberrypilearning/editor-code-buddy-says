## Start the game

## Step 1

When the green flag is clicked, `broadcast`{:class="block3events"} a **New message** called `start`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when green flag clicked
broadcast (start v)
```

## Step 2

On `start`{:class="block3events"}, switch to the `normal`{:class="block3looks"} costume and send a new message called `buddy turn`{:class="block3events"}.

```blocks3
when I receive [start v]
switch costume to (normal v)
broadcast (buddy turn v)
```

## Step 3

When **Code Buddy** receives `buddy turn`{:class="block3events"}, make it say “Watch me” out loud and in a speech bubble.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
```

## Now run your code

Click the green flag. **Code Buddy** plays the `watch me`{:class="block3sound"} sound and says "Watch me".

![Code Buddy says "Watch me" above the move buttons.](images/step_1.png){:width="450px"}
