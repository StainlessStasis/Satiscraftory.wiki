`/factory count [optional: belts/consumers/containers/machines/produces]` - Outputs the global amount of factory components. Includes unloaded chunks and other dimensions

`/factory loaded [see above]` - Outputs the amount of factory components in loaded chunks

`/factory rendered [see above]` - Outputs the amount of factory components in chunks loaded by your client

`/factory setrecipe <recipe> [at/force]` - Sets a machine's recipe, optionally at the specified block coordinate (in the same dimension). The force option will force the machine to clear its buffers and stop crafting so that it can set the new recipe immediately

`/factory presetrecipe <recipe>` - Sets a recipe preset which automatically is applied to any machines you place. Does not persist between game restarts

`/factory [freeze/unfreeze]` - Freezes/unfreezes the ticking of all factories, separately from the server tick

`/findnode <type>` - Locates the nearest Resource Nodes of the specified type