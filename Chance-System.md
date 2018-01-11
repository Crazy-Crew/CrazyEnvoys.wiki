This is how the chance system works in Crazy Envoy when finding the prize of a crate.

**Don't use actual Decimals in the Chance option as that is what the Max Range is meant for.**

### Checking all prizes:
1. Gets the next prize on the list.
2. Checks if its chance is successful.
3. If is successful then it puts the prize into a winning list and if not successful it does nothing.
4. Moves on to the next prize and goes back to step #1 until the last prize is done with.

### After all, prizes have been checked:
1. Goes into the winning list and picks a random prize from that winning list. (It does not worry about chances the prize has in this state)
2. Once the prize is picked it will be given to the player.