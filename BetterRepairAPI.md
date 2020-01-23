# BetterRepairAPI
BetterRepairAPI can be used to create different items manually and make checks easily.
## `com.alonsoaliaga.betterrepair.api.BetterRepairAPI`
### Available methods
### `ItemStack createScrollOfRestoration`
+ Creates Scrolls of restoration using different paramenters.
### `ItemStack createMysteryDust`
+ Creates Mystery dust using different paramenters.
### `ItemStack createRestorerCrystal`
+ Creates Restorer crystals using different paramenters.
### `ItemStack createOldScroll`
+ Creates Old srolls using different paramenters.
### `ItemStack createEfficiencyDust`
+ Creates Efficiency dust using different paramenters.
### `ItemStack createSecurityDust`
+ Creates Security dust using different paramenters.
### `boolean isOldScroll(ItemStack itemStack);`
+ Checks if itemstack is an Old scroll. Caution, this method ignores material!
### `boolean isScrollOfRestoration(ItemStack itemStack);`
+ Check if itemstack is a Scroll of Restoration. Caution, this method ignores material!
### `boolean isMysteryDust(ItemStack itemStack)`
+ Check if itemstack is Mystery dust. Caution, this method ignores material!
### `boolean isEfficiencyDust(ItemStack itemStack)`
+ Check if itemstack is Efficiency dust. Caution, this method ignores material!
### `boolean isSecurityDust(ItemStack itemStack)`
+ Check if itemstack is Security dust. Caution, this method ignores material!
### `ScrollOfRestoration getScrollOfRestoration(ItemStack itemStack)`
+ Return the scroll of restoration information of an itemstack. Cannot return null, `isValid()` method must be used to check if the instance returned is a valid scroll of restoration.