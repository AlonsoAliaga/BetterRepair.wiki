The plugin adds new events that can be used by any developer in a custom plugin to modify results, items, etc..
# ItemRestoreEvent
## Description
Event fired when an item repair cost is being restored. Can be called when using **Scrolls of restoration** or **Restorer crystals**.
## Methods
### `RestoreReason getRestoreReason();`
+ Reason of the restoration. Can be RestoreReason.SCROLL_OF_RESTORATION or RestoreReason.RESTORER_CRYSTAL
### `ItemStack getTargetItem();`
+ Item being restored. This is a copy, not the original, so it can't be modified.
### `boolean isSuccessful();`
+ Check if restoration is succesful. If result is forced, returns the forced result. Always true if RestoreReason is RESTORER_CRYSTAL.
### `void setForcedResult(boolean isSuccessful);`
+ Force a restoration result. Recommended to check RestoreReason before using.
### `void clearForcedResult();`
+ Ignore last forced result. Uses the first result generated.
### `boolean isForcedResult();`
+ Check if result is being forced.
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `void setCancelMessage(String cancelMessage);`
+ Set cancel message, can be null. If not null, message is sent to player automatically.
### `String getCancelMessage();`
+ If cancelled, return cancel message, can be null.
# MysteryDustExamineEvent
### Description
Event fired when a mytery dust is examined.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `String getCustomMessage();`
+ Get custom message for the event.
### `void setCustomMessage(String customMessage);`
+ Set custom message for the event. If not null, this message will be sent instead of the default in configuration.
### `ItemStack getFoundItem()`
+ Get the actual found item. It's a clone, can't be modified.
### `void setFoundItem(ItemStack foundItem)`
+ Set the actual found item. If null, message will be sent but no item will be added.
# OldScrollDustOffEvent
### Description
Event fired when an old scroll is dusted off.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `String getCustomMessage();`
+ Get custom message for the event.
### `void setCustomMessage(String customMessage);`
+ Set custom message for the event. If not null, this message will be sent instead of the default in configuration.
### `OldScrollType getOldScrollType();`
+ Get the old scroll type being dusted off. Can be `OldScrollType.COMMON`, `OldScrollType.RARE,` `OldScrollType.EPIC` or `OldScrollType.LEGENDARY`.
### `ItemStack getFoundItem();`
+ Get the found item. This is clone, can't be modified.
### `void setFoundItem(ItemStack foundItem);`
+ Set the actual found item. If null, message will be sent but no item will be added.