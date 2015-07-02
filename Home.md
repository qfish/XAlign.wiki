Welcome to the XAlign wiki!

### [Trouble Shooting](https://github.com/qfish/XAlign/wiki/Trouble-Shooting)
   * [自定义快捷键/Customize Shortcut](https://github.com/qfish/XAlign/wiki/Trouble-Shooting#shortcut-conflicts-or-customize-shortcit) 

### Here comes a new version Xcode ?!

Try this in your terminal : 
```shell
XCODEUUID=`defaults read /Applications/Xcode.app/Contents/Info DVTPlugInCompatibilityUUID`
for f in ~/Library/Application\ Support/Developer/Shared/Xcode/Plug-ins/*; do defaults write "$f/Contents/Info" DVTPlugInCompatibilityUUIDs -array-add $XCODEUUID; done
```