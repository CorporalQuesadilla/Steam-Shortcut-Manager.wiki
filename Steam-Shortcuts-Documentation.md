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
As you can see, there are several parts to an entry, all on one line using special delimiters. Each entry is consecutive - the delimiters are included with the above formula.

* The data type refers to the input - \x01 indicates String, \x02 indicates boolean, \x00 indicates list
* Strings must be encapsulated in quotes (aside from launch options)
* Bools treat '\x01' as True and '\x00' as False
* Lists are as follows: '\x01' + index + '\x00' + tagContents + '\x00'
* I have no idea about Date. Not sure why LastPlayTime is marked as a bool - it's just 4 characters, usually ending in '[' (maybe?). All 4 being '\x00' is fine too (default?).

# Attributes
              Argument                 Explanation
              --------                 -----------
              Path to Shortcuts.vdf    Requires Your personal ID - steamID3 [U:1:THIS_PART_HERE_COPY_ME] from https://steamidfinder.com/
                                           This is for the local path to your shortcuts.vdf file we're modifying,
                                           located in \Path\To\Steam\userdata\USERIDHERE\config\shortcuts.vdf. Use double quotes.
              Name of program          Whatever you want to call it. In double quotes if it has spaces or other funky characters
              Path to program or URL   In double quotes if the path has spaces or other funky characters
              Path to start program    Basically the folder it's in (use double quotes)
              Path to icon             Optional place to source the icon. In double quotes. BTW, I'm not sure where the Grid/BigPicture image comes from
              Shortcut path            No idea what this is. Just do "" (literally 'the empty string' - two double quotes in a row)
              Launch options           Probably needs double quotes if you got any spaces or other funky characters in there
              Hidden?                  Put a 1 here to make it only visible under "Hidden", anything else won't hide it. You need something though. 0 is fine.
              Allow Desktop Config?    Use controller's Desktop Configurations in this game. Put a 1 to enable it, anything else to disable. You need something though. 0 is fine.
              Allow Steam Overlay?     Put a 1 to enable it, anything else to disable. You need something though. 0 is fine.
              In VR library?           For the 'VR Library' Category. Put a 1 to enable it, anything else to disable. You need something though. 0 is fine.
              Last Play Time           Date last played. No idea how this works yet. For now, put 0 and I'll take care of it (mark it as "Never Played")
              Categories               Any categories you want it to appear in. If you use spaces in a category name, put it in double quotes