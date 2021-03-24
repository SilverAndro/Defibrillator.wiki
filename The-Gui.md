# Navigation

The bar at the top has some basic navigation options, noticeably left/right (when paginated), up/out, and cancel. If you want to go inside a tag, simply left click on it. To find your position inside the tag, hover over the center top icon, which will give some info

# Right click actions

Next to the up/out button is a cycling option that changes what right click does

* Glass: Pass, right click does same as left click (default)
* Emerald: Copy, right click sends a chat message that can be clicked to copy the structure of the tag
* TNT: Delete, right clicking will delete the tag

# Adding tags

To add a tag, click on the "Add tag/Entry" head on the top row. This will open a menu that allows you to add a tag, based on what tags are supported in the current tag (i.e you wont see compound tag as an option inside an IntArray tag). Note that if any tag could be added, number tags are replaced with a single "Number" option that determines the tag value based on the value format.

When you select a tag to add, the menu will close and you will be prompted to respond in chat with certain specifics such as the tag's name/index and its value

### Getting the correct tag out of "Number"

* Float: . + "F" postfix
* Double: . without postfix
* Long: "L" postfix
* Byte: "B" postfix
* Short: "S" postfix
* Int: No postfix