Welcome to the NaMacroJS wiki!

# NaMacroJS V0.1

## About
NaMacroJS(Neoarc's Macro with JavaScript) is simple macro program using Google V8 Javascript Engine.
The process focuses on an easily extensible, editable by the developers.

## System Requirement
* OS
> Windows XP (minimum requirement)

* TTS Engine
> Microsoft Speech Engine 5.3
> Maybe included as default

## Features
* Macro Player
> Javascript runner (Mouse, Keyboard control, TTS, Screen Capture, Image Processing, etc)

* Macro Recorder
> Javascript Generator (Recording Mouse, Keyboard)

## Modules
* Base


* Mouse
> Handling mouse status.
Change cursor position, Button status (down, up), Process Click, etc.
`system.mouse.move(0,0);`

* Keyboard
> Handling Keyboard input.
`system.keyboard.input('a');`
`system.keyboard.typeString('Hello');`
`system.keyboard.on(0x10, function() { alert("hi!"); });`

* Screen
> Capture Screen to Image object, Get Color from Screen Point or etc.                   
`var image = system.screen.capture(100, 100, 500, 500); // [object Image]`
`var color1 = image.getPixel(0, 0); // check pixel color of image coord 0,0`
`var color2 = system.screen.getPixel(100, 100); // check pixel color of screen coord 100, 100`

* SNS (TODO)
> Access SNS more easily.
`twitter.login("id", "pw");
twitter.write("Twit");`

* Extended
> Extended module. (etc)

## Objects
* Window
> Handling win32 window.
> Toggle visible, move, resize, Change text, etc.
`var win = getActiveWindow(); // get current active window as [object Window]`
`win.width = 800; // change width to 800`

* Image
> Handling captured image.
> Get pixel from x,y of Image, etc.
`var image = system.screen.capture(100, 100, 500, 500); // [object Image]`
`var color1 = image.getPixel(0, 0); // check pixel color of image coord 0,0`
`var coord = big_image.findImage(small_image_to_find); // search image from big image`

* File
> Handling file.
> Read, write, move, rename, copy, delete, etc.
`var file = new File("haha.txt", "w"); // open file for write`
`file.write("hahaha hohoho");`
`file.close();`

## Usage
1. Make your own script (must contain 'main' function)
2. Run: NaMacro.exe [your_script.js]
