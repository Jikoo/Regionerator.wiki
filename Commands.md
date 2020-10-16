Regionerator provides `/regionerator` requiring the permission `regionerator.command` to use.

## Subcommands

All subcommands are additional arguments for `/regionerator`.

|Subcommand|Functionality|
|----------|-------------|
|\<no parameters\>|Receive a status report of all configured worlds.|
|check|Check the status of a chunk.|
|reload|Reload the configuration and restart all deletion tasks.|
|pause|Pause deletion tasks. To prevent issues, the plugin will finish the region it is currently checking before pausing.|
|resume|Resume deletion tasks.|
|cache|Check cache/queue counts.|
|flag|Permanently flag an area as visited. Accepts [[flagging parameters\|commands#flagging-parameters]].|
|unflag|Remove the permanent visit flag from an area. Accepts [[flagging parameters\|commands#flagging-parameters]].|

## Flagging Parameters

All flagging parameters are arguments for a flagging subcommand, either `/regionerator flag` or `regionerator unflag`.

|Subcommand|Availability|Functionality|
|----------|------------|-------------|
|\<no parameters\>|Player|Edit flag on current chunk.|
|\<chunkX\> \<chunkZ\>|Player|Edit flag on specified chunk.|
|\<worldName\> \<chunkX\> \<chunkZ\>|Player/Console|Edit flag on specified chunk.|
|selection|Player|Edit flags on all chunks in WorldEdit selection.|