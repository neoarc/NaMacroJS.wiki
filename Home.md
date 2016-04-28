Welcome to the NaMacro wiki!

# NaMacro V1

## About
NaMacro(Neoarc's Macro) is simple macro program using Google V8 Javascript Engine.
The process focuses on an easily extensible, editable by the developers.

## System Requirement
* OS
> Windows XP (minimum requirement)

* TTS Engine
> Microsoft Speech Engine 5.3

## Features
* Macro Player
> Javascript runner (Mouse, Keyboard control, TTS, Screen Capture, Image Processing, etc)

* Macro Recorder
> Javascript Generator (Recording Mouse, Keyboard)

## Modules
* Mouse
> Handling mouse status. 
Change cursor position, Button status (down, up), Process Click, etc.
`system.mouse.move(0,0);`

* Keyboard
> Handling Keyboard input.
`system.keyboard.input('a');`

* Screen
> Capture Screen to Image object, Get Color from Screen Point or etc.                   
`var image = system.screen.capture(100, 100, 500, 500); // [object Image]`
`var color = system.screen.getPixel(100, 100);`

* Twitter? SNS?
> Access twitter.
`twitter.login();
twitter.write("Twit");`

* Extended
> Extended module. (etc)

## Object
* Window
> Handling win32 window.
Toggle visible, move, resize, Change text, etc.

* Image
> Handling captured image.
Get pixel from x,y of Image, etc.

## Macro Player running flow
1. Run NaMacro.exe
2. Load 'NaMacro.js' And Compile Javascript
3. Run function 'main()'
4. Program will be terminated.

