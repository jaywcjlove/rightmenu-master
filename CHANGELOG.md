<p align="right">
  <a href="./CHANGELOG.zh.md">中文</a>
</p>
<!--rehype:style=float: right; bottom: -36px; position: relative;-->

Changelog
===

<a target="_blank" href="https://jaywcjlove.github.io/maslink/?id=6737160756" title="Menuist for macOS">
  <img alt="Menuist for macOS" src="https://jaywcjlove.github.io/sb/download/macos.svg" height="51">
</a>

Renamed 【RightMenu Master】 to 【Menuist】

## [v4.13.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.13.1)

1. fix: fix progress bar animations for delete and cut operations.
2. fix: correct menu description.
3. fix: stop the quick menu window from blocking window drags.

## [v4.13.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.13.0)

1. feat: Show delete progress and allow cancellation.
2. feat: Add confirmation before permanently deleting Finder items.
3. feat: Keep the delete progress panel visible after completion.
4. feat: Show paste progress and keep the result visible on screen.
5. fix: Improve purchase status handling and reliability.
6. fix: Add missing paste progress translations.

## [v4.12.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.12.0)

1. feat: add bookmark setting option in right-click menu.
2. fix: fix bookmark config reading error.

## [v4.11.3](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.11.3)

1. feat: add folder authorization prompt.

## [v4.11.2](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.11.2)

1. fix: resolve crop and paste not working on macOS 27.

## [v4.11.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.11.1)

1. fix: Fix error when adding files in file share
2. fix: Fix Move Up / Move Down buttons not showing in macOS 27 settings

## [v4.11.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.11.0)

1. feat: Update App icon.
2. fix: resolve missing icons in favorite app selection list on macOS 27.+0800
3. fix: resolve authorization issue when locating app position.
4. fix: Fix jitter on appearance of menu bar button icons.

## [v4.10.2](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.10.2)

1. fix: Fix sidebar styling issues on macOS 26

## [v4.10.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.10.1)

1. fix: Fix missing badge for locked folders with custom icons.
2. fix: Fix inverted logic of hide free app menu switch.
3. style: Optimize sidebar styles.

## [v4.10.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.10.0)

1. feat: add POSIX permission copy Finder extension
2. feat: add permission access for network shared volumes.
3. feat: add refresh button in settings page
4. fix: Fix missing favorite app icons in status bar
5. fix: polish settings toolbar menu and form layout

## [v4.9.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.9.0)

1. Added image EXIF removal tool.
2. Added context menu support for creating aliases and hard links.
3. Fixed multiple file sharing issues.
4. Fixed the reversed state of the recommended apps toggle.
5. Improved NSMenuItem symbol image visibility on macOS 27+.

## [v4.8.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.8.0)

1. feat: add file hash calculator to context menu
2. feat: add Icon Composer .icon preview extension
3. fix: reveal external volumes in Finder without sandbox access

## [v4.7.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.7.0)

1. feat: add Icon Composer .icon preview extension
2. feat: auto-show external drives in status bar menu
3. fix: reveal external volumes in Finder without sandbox access
4. fix: auto-authorize common folders and fix reauth checks

## [v4.6.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.6.0)

1. feat: add Icon Composer .icon preview extension
2. feat: auto-show external drives in status bar menu
3. fix: reveal external volumes in Finder without sandbox access
4. fix: auto-authorize common folders and fix reauth checks

## [v4.5.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.5.0)

1. feat: Add support for more languages
2. fix: Optimize app list integration and window focus
3. fix: Automatically focus the settings window on launch
4. fix: Resolve the issue where settings window cannot be brought to front
5. fix: Fix display error of Dock right-click menu
6. perf: Replace the syntax highlighter for Quick Look
7. refactor: Optimize UI components and utility functions

## [v4.4.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.4.0)

1. feat: Add "Hide menu" option in status bar menu settings
2. fix: Fix internationalization display error.
3. fix: Resolve issue with paid unlock verification error.

## [v4.3.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.3.0)

1. feat: add hide menu option to the context menu. 
2. perf: improve context menu pop-up performance, reduce delay. 
3. perf: optimize sidebar disable-hide behavior 
4. fix: fix issue with hidden "More Apps" settings option. 
5. fix: Fix failure to open settings.

## [v4.2.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.2.0)

1. feat: Optimize quick navigation menu display performance.
2. feat: optimize authorization navigation
3. perf: Optimize folder authorization.
4. perf: Optimize Finder extension preview code highlighting.

## [v4.1.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.1.0)

1. feat: Added option to set frequent folders as website navigation.
2. feat: Added new commonly used script features.
3. ui: Improved the appearance of the settings UI.
4. fix: Fixed issue where opening settings required two clicks on the Dock.
5. fix: Fixed problem with settings window not appearing in front.

## [v4.0.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v4.0.0)

1. feat: Support for macOS 26.
2. feat: Option to view frequently used apps in Finder.
3. fixed: Resolved permission issue when opening the menu bar app on macOS 26.
4. perf: Streamlined the permission authorization process.
5. perf: Enhanced the performance of loading frequently used apps.
6. perf: Reduced memory usage when loading icons.
7. perf: Boosted icon loading speed.
8. perf: Enhanced the file sharing settings interface.

## [v3.2.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v3.2.0)

1. perf: improve performance of status bar menu icon rendering.
2. perf: optimize Finder extension performance with icon caching.
3. perf：cache frequently used app icons to improve performance.
3. feat: Add Locked File/Folder menu.
4. feat: add visibility toggle for Common Folders in Finder.

## [v3.1.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v3.1.0)

1. fix: Fixed default settings window position.
2. fix: Fixed missing help page redirect when plugin is disabled.
3. ui: Optimized settings UI for commonly used apps.
4. fix: Fixed folder addition restriction issue.

## [v3.0.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v3.0.1)

1. fix: fix auth issue in search result menu
2. chore: update sponsor payment description

## [v3.0.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v3.0.0)

Renamed 【RightMenu Master】 to 【Menuist】

1. refactor: rename RightMenuMaster to Menuist.
2. feat: optimize icon loading.
3. pref: optimize import of frequently used apps.
4. chore: update help page.

## [v2.4.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v2.4.1)

1. fix: resolve Finder extension re-authorization issue after reboot.

## [v2.4.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v2.4.0)

1. feat: Add option to hide in folder menu.
2. feat: add Dock icon context menu.
3. chore: remove redundant items from status bar menu.

## [v2.3.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v2.3.0)

1. feat: Add drag-and-drop support for new files.
2. feat: Add drag-and-drop support for file sharing.
3. feat: Add drag-and-drop support for frequently used apps.
4. feat: Add support for dragging and dropping common folders.
5. feat: Add drag-and-drop support for authorized folders.

## [v2.2.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v2.2.0)

1. feat: Add "Open in Xcode" menu for recognizing Xcode project 

## [v2.1.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v2.1.0)

1. fix: Fixed custom folder color addition issue
2. feat: Added Enable QuickLook setting

## [v2.0.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v2.0.0)

1. Update: modify App Groups ID (will cause loss of old settings data). 
2. Feat: add expand setting for frequently used apps in status bar.
3. Feat: add quick navigation feature.
4. Fix: display new permission authorization settings.
5. Fix: resolve issue with Open Git Remote URL menu.
6. Chore: optimize default main menu.

## [v1.17.2](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.17.2)

1. Fix: Resolve menu bar folder permission issue.
2. Fix: Fix i18n display issue.

## [v1.17.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.17.1)

1. fix: fix a minor bug

## [v1.17.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.17.0)

1. feat: add menu bar folder to display files.
2. feat: add show folder icon.
3. fix: fix menu bar authorization issue.
4. chore: check for receipt existence.
5. fix: resolve menu display internationalization issue.

## [v1.16.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.16.0)

1. feat: Add right-click menu for new file template settings
2. feat: Add option to quickly add common folders to right-click menu
3. feat: Add setting to open folder in Finder
4. fix: Show alert when folder does not exist
5. chore: Remove shortcut key settings

## [v1.15.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.15.0)

1. Feat: Add folder authorization prompt to the menu bar.
2. Feat: Support folder creation in folder selection.
3. Fix: Fix check for updates error.
4. Fix: Fix partial reauthorization issue after restart.
5. Fix: Update Finder activation method for macOS 14+ compatibility.
6. Fix: Fix menubar menu URL error.

## [v1.14.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.14.0)

1. feat: enhance error message for file sharing service.
2. feat: add Share File option to the menu bar.
3. fix: fix sync issue between cut shortcut and menu operation.
4. fix: fix the share popup selection box in the menu bar.

## [v1.13.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.13.0)

1. feat: add separate settings for menu bar icon.
2. feat: add parent folder navigation in the menu bar.
3. feat: add version update check.
4. fix: fix UI freeze caused by popup dialog.

## [v1.12.1](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.12.1)

1. chore: remove FullDiskAccess permission settings.

## [v1.12.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.12.0)

1. feat: Add "Open in Xcode" to menu bar folders.
2. fix: Fix folder icon issue.
3. feat: Add enable/disable Quick Look setting.
4. perf: Optimize Finder icon loading performance.

## [v1.11.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.11.0)

1. feat: Add `copyTo` menu.
2. feat: Add `reset folder icon` menu.
3. feat: Add history tracking for target folders in move operations.
4. feat: Add `moveTo` menu.
5. feat: Add `create icns icon` menu.
6. feat: Add `convertTo` menu.
7. fix: Fix issue with selected files.
8. feat: Add shortcuts ⌘X/⌘V for cut and paste.

## [v1.10.0](https://github.com/jaywcjlove/rightmenu-master/releases/tag/v1.10.0)

1. fix: fix issue with jumping to enable Finder extension on macOS 15.2
2. fix: fix issue with title not appearing on macOS 15.2
3. feat: add Cut and Paste menu
4. feat: add sendToDesktopSymlink menu
5. fix: resolve issue with default window opening position

## v1.9.0

1. fix: Improved the authorization flow.  
2. feat: Added recognition for Xcode projects in the folder list.  
3. fix: Resolved the issue with the folder color setting menu display.  

## v1.8.0

1. 性能优化：缓存图标以提高性能。
2. 功能新增：添加文件夹图标颜色设置功能。
3. 功能新增：为显示常用应用程序添加状态栏菜单。

## v1.7.0

1. feat: Add "show total size" menu.  
2. feat: Add sorting options for the context menu.  
3. feat: Add detailed URL display to the Git remote menu.  
4. perf: Optimize icon loading to resolve performance issues.  
5. fix: Fix issue with loading volumes.  
6. fix: Fix display issue of mounted volumes in the context menu.  
7. chore: Optimize file size calculation logic.  
8. chore: Optimize Finder popup dialog message.  

## v1.6.0

1. Feat: Add a menu bar option for common folder folding settings.  
2. Feat: Detect Git files and add an "Open Remote URL" menu option.  

## v1.5.0

1. Feat: Add quick add to NewFile menu.  
2. Feat: Add quick add to common folders menu.  
3. Feat: Add more common folder settings.  
4. Feat: Add status bar folder submenus.  
5. Feat: Add error prompt for payment failures.  
6. Feat: Add menu to paste clipboard image into folder.  
7. Fix: Set the app language to follow the system by default.  
8. Fix: Fix issue with subfolders in common folders.  
9. Fix: Fix payment logic error.  
10. Perf: Optimize folder history menu.  
11. Refactor: Optimize reauthentication process.  

## v1.4.0

1. Feat: Add quick add to NewFile menu.  
2. Feat: Add quick add to common folders menu.  
3. Feat: Add more common folder settings.  
4. Feat: Add status bar folder submenus.  
5. Feat: Add error prompt for payment failures.  
6. Feat: Add menu to paste clipboard image into folder.  
7. Fix: Set the app language to follow the system by default.  
8. Fix: Fix issue with subfolders in common folders.  
9. Fix: Fix payment logic error.  
10. Perf: Optimize folder history menu.  
11. Refactor: Optimize reauthentication process.  

## v1.3.0

- feat: Improved performance by shrinking Finder icon size.  
- feat: Added folder history to the status bar menu.  
- feat: Supported reordering of frequently used folders.  
- feat: Enabled adding common apps through folder selection.  
- feat: Added common folders to the status bar menu.  

## v1.2.0

1. Fix: Fixed sidebar menu click issue on macOS 14.
2. Feat: Added folder history count setting.
3. Pref: Optimized icon import for better performance.
4. Perf: Improved right-click menu loading performance.
5. Feat: Added "Folder History" feature.
6. Fix: issue caused by Chinese file names

## v1.1.0

1. feat: Add a settings shortcut to the right-click menu.
2. feat: Add an import default common app feature.
3. feat: Add a common app feature.
4. feat: Add a `Collapse ContextMenu` feature.
