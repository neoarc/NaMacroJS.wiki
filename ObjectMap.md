# Global
### Methods
- include(filename:string)
- sleep(milliseconds:number)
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
- findProcesses (TODO)
- findTrays (TODO)
- ttsSpeak(text)
- exit()
- notify(message) (TODO)

# consoleWindow
-> Console window where text is printed via the print or trace methods.

# system
### Properties
- mouse
- keyboard
- screen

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

# system.keyboard
### Properties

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

# Window
### Properties
- x
- y
- width
- height
- text
- class
- topmost
- visible
- childs (TODO)

### Methods
- constructor()
- move(x, y[, width, height])
- activate()
- addControl(type, x, y, width, height[, text[, visible[, command_callback]]])
- findChild (TODO)

# Image
### Properties
- width
- height

### Methods
- constructor(filename)
- getPixel(x, y)
- findImage(image_object) : {x, y}

# File
### Properties
- name
- extension (TODO)
- path (TODO)
- fullpath (TODO)
- size (TODO)
- hash (TODO)

### Methods
- constructor(filename)
- read()
- readBytes() (TODO)
- write(text)
- close()