## Commands

### `UIDevConsole`

- `UIDevConsole.Clear`
  - Clear the developer console.

### `GreymanSpawner`

- `GreymanSpawner.Spawn`
  - Spawn the grey man.

### `DreamSystem`

- `DreamSystem.ForceEndDream`
  - Ends the current dream.

- `DreamSystem.SkipSong`
  - Skips the current song.

- `DreamSystem.ListDreamEnvironments`
  - Lists how many environments this dream has.

- `DreamSystem.ApplyDreamEnvironment (int number)`
  - Applies the environment number to the dream. Use `ListDreamEnvironments` to get the range of values for number.

- `DreamSystem.SwitchTextures (int number)`
  - Applies the given texture set. Valid for numbers from 0 to 3.

- `DreamSystem.LoadDream (string dreamPath)`
  - Loads a given dream. The path to the dream is relative to the `levels` folder in `StreamingAssets`.

- `DreamSystem.PlaySong (string songPath)`
  - Plays a given song. The path to the song is relative to the `music` folder in `StreamingAssets`.

### `PlayerMovement`
- `PlayerMovement.GravityMultiplier (float number)`
- `PlayerMovement.LinkDelay (float number)`
- `PlayerMovement.WalkMoveSpeed (float number)`
- `PlayerMovement.RunMoveSpeed (float number)`
- `PlayerMovement.StepTimeSeconds (float number)`
- `PlayerMovement.HeadBobAmount (float number)`

### `Screenshotter`
- `Screenshotter.TakeScreenshot`
  - Takes a screenshot. Saves it to `AppData/Local/Figglewatts/LSDR/screenshots/`. You can also do this by pressing F9.