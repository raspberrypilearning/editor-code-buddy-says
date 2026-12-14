## Start the game

Get **Code Buddy** ready to perform the first move.

## Step 1

Add `when green flag clicked`{:class="block3events"} and `broadcast ()`{:class="block3events"}. Open the drop-down in `broadcast ()`{:class="block3events"}, choose **New message** and name it `start`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when green flag clicked
broadcast (start v)
```

## Step 2

Add `when I receive ()`{:class="block3events"} for `start`{:class="block3events"}, then `switch costume to ()`{:class="block3looks"} and `broadcast ()`{:class="block3events"}. Make a new message called `buddy turn`{:class="block3events"}.

```blocks3
when I receive [start v]
switch costume to (normal v)
broadcast (buddy turn v)
```

## Step 3

Add `when I receive ()`{:class="block3events"} for `buddy turn`{:class="block3events"}, then `wait () seconds`{:class="block3control"}, `start sound ()`{:class="block3sound"} and `say () for () seconds`{:class="block3looks"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
```

## Now run your code

Click the green flag. **Code Buddy** plays the `watch me`{:class="block3sound"} sound and says "Watch me".

![Code Buddy says "Watch me" above the move buttons.](images/step_1.png){:width="450px"}
