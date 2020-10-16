A collection of frequently asked questions. Please check here first before opening an issue!

## What does this plugin actually do?
Regionerator runs in the background, periodically trying to delete area that is considered disused from configured worlds. This results in reduced world size and refreshed area for exploration and mining.

## My server is lagging! What can I do?
Try reducing chunks-per-deletion. After the initial run, during which there's a lot of area to delete, it runs a lot more smoothly.

## Why is it taking so long to start deleting area?
Regionerator doesn't magically know what has and hasn't been visited. It needs to gather data for as long as it takes chunks to become unvisited before it can tell what's safe to delete. Regionerator does fall through to Minecraft's internal last modification timestamp, but this requires the chunk to have actually been modified (entity movement, block changes, etc.), not just visited.

## Why does regeneration take so long?
If cycles are taking too long for your taste, try increasing chunks-per-deletion or decreasing ticks-per-deletion.

## Do you support custom world generators?
Regionerator doesn't regenerate area, it deletes it. Whatever world generator you're using will then provide the chunk when it generates again.

## Do you support this plugin?
Please see the [[Hooks]] page for information about current/potential new plugin support.

## How can I test a protection hook?
Please see the [[Testing|Testing#testing-a-hook]] page for more detailed testing methods.

## How can I force deletion to run early?
Please see the [[Testing|Testing#testing-deletion]] page for more detailed testing methods.

## Why isn't my world getting smaller?
Regionerator only directly affects world size when deleting entire regions. When Regionerator "deletes" a chunk, it actually rewrites the part of the region file that Minecraft uses to locate the chunk's data. Minecraft only optimizes the size of regions on write, so you won't see any change in file size until the region is loaded again.

If you believe that there is an error (i.e. you have logs stating regions are deleted but world size does not decrease) please enable `HIGH` debug logging and [open an issue](https://github.com/Jikoo/Regionerator/issues/new/choose) with the logs.