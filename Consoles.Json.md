Consoles.json is the file which FilePlayer uses to load its frontend. In order to use this application, the consoles.json file should at least have one entry. The Json takes the following form:
Object with one property "consoles" which is an array of objects. Below is an example, add all of the fields for each console object within the consoles array. 


**Example:**

> {"consoles": [
>   {
>     "apppath": "F:\\EMU\\Snes9X\\snes9x-x64.exe",
>     "consolename": "Super Nintendo Entertainment System",
>     "extension": "smc",
>     "filespath": "F:\\ROMS\\SNES Roms\\",
>     "titlesubstring": "Snes9X",
>     "maxandfocusscript": "",
>     "arguments":  "-fullscreen"
>   },
>   {
>     "apppath": "F:\\EMU\\Nestopia\\nestopia.exe",
>     "consolename": "Nintendo Entertainment System",
>     "extension": "nes",
>     "filespath": "F:\\ROMS\\NES Roms\\",
>     "titlesubstring": "Nestopia",
>     "maxandfocusscript": "",
>     "arguments":  ""
>   },
>   {
>     "apppath": "F:\\EMU\\Fusion364\\Fusion.exe",
>     "consolename": "Genesis",
>     "extension": "bin",
>     "filespath": "F:\\ROMS\\MEGA DRIVE (Genesis) Roms\\",
>     "titlesubstring": "Fusion",
>     "maxandfocusscript": "",
>     "arguments":  "-fullscreen"
>   }

> ]}


"apppath" = Full file path to application which will open files of this type
"consolename" = User defined name of application or platform which will open these files
"extension" = Extension (not including '.') of files to associate with the app at "apppath"
"filespath" = Directory holding files to be used with application at "apppath"
"titlesubstring" = Static portion of application title. Used to maximize/minimize application
"maxandfocusscript" = Currently not in use.
"arguments" = Command line arguments to make application at "apppath" open according to user preferences