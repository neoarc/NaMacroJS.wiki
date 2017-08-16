# Global
### Methods
- include(filename)
- sleep(milliseconds)
- setInterval(interval, callback_function)
- clearInterval(timer_id)
- setTimeout(milliseconds, callback_function)
- alert(message[, title[, type]])
- confirm(message[, title])
- prompt(message[, title[, default_message]])
- print(text)
- trace(text)
- getWindow(x, y)
- getActiveWindow()
- findWindows(title)
- findProcesses (TODO) `find process with conditions`
- findTrays (TODO) (check)
- ttsSpeak(text)
- exit()
- notify(message)
- fetch(url[, options]) : [Promise Object] `similar with fetch API in web`

# consoleWindow
> Console window where text is printed via the print or trace methods.

# system
### Properties
- mouse
- keyboard
- screen
- pcname `pc name, ex: DESKTOP-ABC`
- username `logged-in user name, ex: neoarc`
- clipboard (TODO) `clipboard data? object?`
- registry (TODO)

### Methods
- execute(exepath[, arguments[, is_show]]) `run process only (async)`
- executeSync(exepath[, arguments[, is_show]]) `run process, returns exit code`

# system.mouse
### Properties
- x
- y

### Methods
- move(x, y)
- click([x, y])
- lbuttonDown([x, y])
- lbuttonUp([x, y])
- rbuttonDown([x, y])
- rbuttonUp([x, y])
- wheelDown([x, y]) (TODO)
- wheelUp([x, y]) (TODO)
- postMove(x, y) (TODO)
- postLbuttonDown([x, y]) `Post Message WM_LBUTTONDOWN`
- postLbuttonUp([x, y]) `Post Message WM_LBUTTONUP`
- postRbuttonDown([x, y]) (TODO)
- postRbuttonUp([x, y]) (TODO)

# system.keyboard
### Properties
> none

### Methods
- down(key_code)
- up(key_code)
- typeString(text)
- on(key_code, hotkey_handler_function)

# system.screen
### Properties
- width
- height

### Methods
- capture(x, y, width, height)
- findColor(color[, x, y, width, height])
- getPixel(x, y)
- setAero(is_aero:boolean)

# system.registry
### Properties
- * (any keyname) (TODO) (check) `system.registry["current_user/aaa/bbb/key"]`

### Methods
- get(key) (TODO)
- set(key, value) (TODO)

# Window
### Constructor
- new Window()

### Properties
- x
- y
- width
- height
- clientWidth
- clientHeight
- text
- class
- topmost
- visible
- childs (TODO) `access all child windows`
- state `normal, maximized, minimized`
- icon (TODO) `access window icon`

### Methods
- create([x, y[, width, height]])
- move(x, y[, width, height])
- activate()
- addControl(type, x, y, width, height[, text[, visible[, command_callback_function]]])
- findChild (TODO) `find child windows with conditions`

# Image
### Constructor
- new Image(filename)

### Properties
- width
- height

### Methods
- getPixel(x, y)
- findImage(image_object) : { x, y }
- reset() `reset buffer Immediately (for faster clear memory)`
- save(filename) `save to image file (aaa.bmp | aaa.jpg | aaa.png | ...)`

# File
### Constructor
- new File(filename[, mode])

### Properties
- name `full path (TODO: change to relative path)`
- extension (TODO) `file extension`
- path (TODO) `path only`
- fullpath (TODO) `full path`
- size (TODO) `file size`
- hash (TODO) `hashcode`
- exist `check file exist (true | false)`
-
### Methods
- read()
- readBytes() (TODO) (check)
- write(text)
- move (TODO) (check: static?)
- rename (TODO) (check: static?)
- copy (TODO) (check: static?)
- close()

### Class Methods (Static)
- getFileList (TODO)
