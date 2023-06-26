This page serves as documentation about the original game and its file formats, mostly the level files. This is what we use as reference whilst developing this application. At this point in time, it is far from complete and misses a lot of nuance and details. As we develop new features and test the limits of the game, we update this page to reflect our newest findings.

These results are found through extensive testing and modifying game files. We try make this as accurate as possible, however, we are not perfect! If you happen to find a mistake, please let us know! You can open an issue here on GitHub with the 'Documentation' tag.

# Tiles
The tile layer has a `data` attribute which is a large array. This array consists of integers from 0 to 8. These integers represent a single cell according to the following list.
* `0`: Air
* `1`: Ground
* `2`: Top slope facing right
* `3`: Top slope facing left
* `4`: Bottom slope facing left
* `5`: Bottom slope facing right
* `6`: Water
* `7`: Lava
* `8`: Acid

**NOTE:** The edges of fluids are figured out by the rendering engine. The first and last of a fluid type in the level file will get a sloped edge when rendered.

# Mechanical groups
Objects that control something else or get controlled by something all have a `properties.group` attributes. This value is an integer, starting from `1`. This matches the controls with the part. In addition, it also gives the objects a color. For the group to color exchange, this table can be derived.
* `1`: Red
* `2`: Green
* `3`: Blue
* `4`: Yellow
* `5`: Magenta
* `6`: Light Blue
* `7`: Violet
* `8`: White

# Objects
## Identifiers
The objects are divided into different groups: "Chars" and "Objects". The "Chars" contain everything related to the characters, the spawns, doors and the diamonds. However, the "Objects" are divided between "Objects" and "Large objects" in the tile-set files.

Almost all objects are identified by their `gid` attribute, with a few notable exceptions. The moving platforms and the hanging platforms are defined by their `type` attribute.

### Chars
* `16`: Spawn FB
* `17`: Spawn WG
* `18`: Door FB
* `19`: Door WG
* `20`: Diamond FB
* `21`: Diamond WG
* `22`: Diamond Silver
* `23`: Diamond FBWG

**NOTE:** The FBWG (Fireboy AND Watergirl) diamond is not found in the original levels, but is still fully functional. This diamond appears as a regular diamond, but split vertically through the middle. Both characters are able to collect this diamond.

### Objects
* `24`: Button
* `25`: Lever (off-position is left)
* `26`: Lever (off-position is right)
* `27`: Box (normal weight, light gray)
* `29`: Light transmitter
* `30`: Rotating mirror box
* `31`: Light receiver
* `34`: Ball
* `35`: Rotating mirror
* `36`: Mirror box
* `37`: Heavy box (normal box, but denser and darker gray)
* `38`: Timed button
* `39`: Wind generator
* `40`: Portal (white side on the left)
* `41`: Portal (white side on the right)

* Platform, type = "platform"
* Slider, type = "slider"
* Hanger, type = "hanging"

## Multiple spawns and doors
Whilst not appearing in the game, it is possible to have multiple spawn points (for a single character) and multiple doors. This introduces some noteworthy behavior.

### Controlling the players
All players of the same type get controlled together, they move as one. When one or multiple hits an obstacle, it will walk against it until the controller lets go. This behavior is similar to moving both characters in sync by hitting the keys at the same time.

### Ending the game
Multiple characters are in game at the same time. However, only single one (of the same type) needs to enter a door to complete the game.

Conversely, all of them have to die in fluids for the game to be over.

## Multiple silver diamonds
In addition to having multiple spawns and doors, it is also possible to add multiple 'Silver' diamonds. In this case, only one needs to be collected to count the win.

## Templates
Listed below are templates for how objects are represented in the game file.

### Char
```json
{
   "gid":0,
   "height":0,
   "id":0,
   "name":"",
   "rotation":0,
   "type":"",
   "visible":true,
   "width":0,
   "x":0,
   "y":0
}
```

### Objects
```json
{
   "gid": 0,
   "height": 0,
   "id": 0,
   "name": "",
   "polyline":[
      {
         "x":0,
         "y":0,
      },
      {
         "x":0,
         "y":0,
      }
   ],
   "properties":{
      "dx": 0,
      "dy": 0,
      "group": 0,
      "barWidth":0,
      "density":0,
      "fullRotation":false,
      "max":0,
      "min":0,
      "color":"",
      "time":0,
   },
   "propertytypes":{
      "dx": "int",
      "dy":" int",
      "group": "int",
      "barWidth": "float",
      "density": "float",
      "fullRotation": "bool",
      "max": "float",
      "min": "float",
      "color": "string",
      "time": int,
   },
   "rotation": 0,
   "type": "",
   "visible": true,
   "width": 0,
   "x": 0,
   "y": 0
}
```
**NOTE:** This is template that is build for most objects and platform. This will not work for everything. After more research we will update this to be more accurate and helpful.