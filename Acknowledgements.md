# Included Source Code

### [NetNewsWire](https://github.com/Ranchero-Software/NetNewsWire)
Various pieces of NetNewsWire were incorporated as needed. For example, the Mac Preferences and iOS Settings
were lifted initially from NetNewsWire and modified to work with Zavala.

### [RSAppMovementMonitor](https://github.com/RedSweater/RSAppMovementMonitor)
This class gracefully handles user movement of a running Mac app. 

### [SearchTextField](https://github.com/apasccon/SearchTextField)
This class was copied in and modified to provide autocomplete suggestions.

### [KeyboardTableView](https://github.com/douglashill/KeyboardKit)
This class was copied in and modified to provide keyboard capabilities to the suggestions from SearchTextField.

### [RSCore](https://github.com/Ranchero-Software/RSCore)
Some classes from RSCore were used to provide common functionality and are included in the VinUtility package.

# Dependencies

### [Swift Collections](https://github.com/apple/swift-collections)
Because OrderedSets are awesome.

### [MarkdownAttributedString](https://github.com/chockenberry/MarkdownAttributedString)
This is used for import and export of markdown strings. These are used in markdown file exports and OPML imports and exports.  Thanks Craig!

### [SWXMLHash](https://github.com/drmohundro/SWXMLHash)
This is a simple XML parser and currently is only used for importing OPML files. It should be trivial to replace
if necessary.