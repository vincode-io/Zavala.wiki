# Included Source Code

### [NetNewsWire](https://github.com/Ranchero-Software/NetNewsWire)
Various pieces of NetNewsWire were incorporated as needed. For example, the Mac Preferences and iOS Settings
were lifted initially from NetNewsWire and modified to work with Zavala.

### [SearchTextField](https://github.com/apasccon/SearchTextField)
This class was copied in and modified to provide autocomplete suggestions.

### [KeyboardTableView](https://github.com/douglashill/KeyboardKit)
This class was copied in and modified to provide keyboard capabilities to the suggestions from SearchTextField.

# Dependencies

### [RSCore](https://github.com/Ranchero-Software/RSCore)
Used to supplement Apple's core frameworks like Foundation, AppKit, UIKIt, etc...  Also used by NetNewsWire.  Thanks Brent!

### [MarkdownAttributedString](https://github.com/chockenberry/MarkdownAttributedString)
This is used for import and export of markdown strings. These are used in markdown file exports and OPML imports and exports.  Thanks Craig!

### [SWXMLHash](https://github.com/drmohundro/SWXMLHash)
This is a simple XML parser and currently is only used for importing OPML files. It should be trivial to replace
if necessary.

### [Sparkle](https://github.com/sparkle-project/Sparkle)
Used to distribute updates on the Mac.

### [PLCrashReporter](https://github.com/microsoft/plcrashreporter)
Used to gather and send crash reports on the Mac.