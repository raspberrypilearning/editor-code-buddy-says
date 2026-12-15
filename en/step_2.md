## Make Code Buddy wave

## Step 1

In `My Blocks`{:class="block3myblocks"}, choose **Make a Block**. Name it `perform_move`{:class="block3myblocks"}.

Choose **Add an input number or text**. Name the input `move`{:class="block3myblocks"} and click **OK**.

![The Make a Block window with a block called perform_move and an input called move.](images/make-a-block.png){:width="400px"}

## Step 2

Use `if <> then`{:class="block3control"} to check whether the move is `wave`{:class="block3operators"}. Drag `move`{:class="block3myblocks"} from the `define`{:class="block3myblocks"} block into `() = ()`{:class="block3operators"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
define perform_move (move :: custom)
if <(move :: custom) = [wave]> then
end
```

## Step 3

Inside the `if`{:class="block3control"}, switch to the `wave`{:class="block3looks"} costume and back to `normal`{:class="block3looks"}. Pause after each change.

```blocks3
define perform_move (move :: custom)
if <(move :: custom) = [wave]> then
+switch costume to (wave v)
+wait (0.5) seconds
+switch costume to (normal v)
+wait (0.5) seconds
end
```

## Step 4

After “Watch me”, use `perform_move`{:class="block3myblocks"} to ask **Code Buddy** to wave.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+perform_move [wave] :: custom
```

## Now run your code

Click the green flag. **Code Buddy** says "Watch me", then waves.

![Code Buddy says "Watch me", waves, then goes back to normal.](images/step_2.gif){:width="450px"}

> [!DEBUG]
>
> If **Code Buddy** says “Watch me” but doesn’t wave, check that you typed `wave`{:class="block3myblocks"} in both `perform_move`{:class="block3myblocks"} and the `() = ()`{:class="block3operators"} block. Look for extra spaces.
