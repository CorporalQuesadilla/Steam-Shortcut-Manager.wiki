# Introduction

Steam shortcuts allow games and other applications to be launched through Steam. This is beneficial for multiple reasons, such as having a unified library for all games on your computer or easy-to-modify custom controller mappings for non-Steam games.

The miniature database holding all the information about the non-Steam shortcuts for that device are stored locally in Steam\userdata\ID_HERE\config\\**shortcuts.vdf**

# File Structure

The file is a simple, single-line database. It uses a few weird ASCII characters as delimiters and to denote data types.

The file always begins with 

```
\x00shortcuts\x00
```
contains all shortcuts consecutively,

and ends with
```
\x08\x08
```

# Shortcut Entry Structure
Each entry follows this pattern following pattern. I think making an actual table makes this harder to understand, so I'll show you an excerpt of my code. As long as you understand basic concatenation, you should be able to read this.
```
    # Key                # Data Type  # Internal Name       # Delimiter     # Input             # Delimiter
    full_entryID        =                                      '\x00'  +  var_entryID        +  '\x00'
    full_appName        =  '\x01'  +  'appname'             +  '\x00'  +  var_appName        +  '\x00'
    full_quotedPath     =  '\x01'  +  'exe'                 +  '\x00'  +  var_unquotedPath   +  '\x00'
    full_startDir       =  '\x01'  +  'StartDir'            +  '\x00'  +  var_startDir       +  '\x00'
    full_iconPath       =  '\x01'  +  'icon'                +  '\x00'  +  var_iconPath       +  '\x00'
    full_shortcutPath   =  '\x01'  +  'ShortcutPath'        +  '\x00'  +  var_shortcutPath   +  '\x00'
    full_launchOptions  =  '\x01'  +  'LaunchOptions'       +  '\x00'  +  var_launchOptions  +  '\x00'
    full_isHidden       =  '\x02'  +  'IsHidden'            +  '\x00'  +  var_isHidden       +  '\x00\x00\x00'
    full_allowDeskConf  =  '\x02'  +  'AllowDesktopConfig'  +  '\x00'  +  var_allowDeskConf  +  '\x00\x00\x00'
    full_allowOverlay   =  '\x02'  +  'AllowOverlay'        +  '\x00'  +  var_allowOverlay   +  '\x00\x00\x00'
    full_openVR         =  '\x02'  +  'OpenVR'              +  '\x00'  +  var_openVR         +  '\x00\x00\x00'
    full_lastPlayTime   =  '\x02'  +  'LastPlayTime'        +  '\x00'  +  var_lastPlayTime
    full_tags           =  '\x00'  +  'tags'                +  '\x00'  +  var_tags           +  '\x08\x08'

    newEntry = full_entryID + full_appName + full_quotedPath + full_startDir + full_iconPath + full_shortcutPath + full_launchOptions + full_isHidden + full_allowDeskConf + full_allowOverlay + full_openVR + full_tags
    return newEntry
```
As you can see, there are several parts to an entry, all on one line using special delimiters. Each entry is consecutive - the delimiters between entries are included with the above formula. As such, my program simply inserts entries before the final two characters of the file. I also try to detect the last known entryID and increment by 1.

* The data type refers to the input - \x01 indicates String, \x02 indicates boolean, \x00 indicates list
* Strings must be encapsulated in quotes (aside from launch options)
* Bools treat '\x01' as True and '\x00' as False
* Lists are as follows: '\x01' + index + '\x00' + Contents + '\x00'. Just repeat this for multiple entries and increment the index. The only list is the 'tags' - the categories you want it to appear under. Contents refers to the string representing the category name.
* I have no idea about Date. Not sure why LastPlayTime is marked as a bool - it's just 4 characters, usually ending in '[' (maybe?). All 4 being '\x00' is fine too (default?).

# Attributes
              Attribute |                Explanation
              --------   |              -----------
              Entry ID    |             The shortcut's ID. First shortcut is 0. Not sure if there's any harm skipping around.              
              App Name     |            Name of the shortcut
              exe           |           Quoted path to the executable OR its URL. Yes, even steam:// links work!
              StartDir       |          Quoted path to the directory above lies in.
              icon            |         Optional place to source the icon. Also in double quotes. BTW, I'm not sure where the Grid/BigPicture image comes from.
              Shortcut Path    |        No idea what this is. Just do "" (literally 'the empty string' - two double quotes in a row)
              Launch Options    |       Any arguments to pass to the executable. Again, probably in quotes.
              Is Hidden          |      If it's in the "Hidden" subset of the library. Boolean.
              Allow Desktop Config|     Use controller's Desktop Configurations in this game. Boolean.
              Allow Steam Overlay  |    Allows hotkey (typically shift+tab) to open Steam overlay in-game. Boolean.
              In VR library         |   For the 'VR Library' Category. Boolean.
              Last Play Time         |  Date last played. "Never played" is four consecutive \x00.
              Tags                    | Any categories you want it to appear in. List.