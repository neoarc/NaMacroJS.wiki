Welcome to the NaMacro wiki!

# NaMacro V1

## About
NaMacro(Neoarc's Macro) is simple macro program using Google V8 Javascript Engine.
The process focuses on an easily extensible, editable by the developers. (I hate the bad GUI Macro :-1: )

## System Requirement
* OS
Windows XP

* TTS Engine
sdk: http://www.microsoft.com/downloads/details.aspx?FamilyID=5e86ec97-40a7-453f-b0ee-6583171b4530&DisplayLang=en
document: https://msdn.microsoft.com/en-us/library/ms717077%28v=vs.85%29.aspx

## Features
* Macro Player
> Javascript runner (Mouse, Keyboard control, TTS, Screen Capture, Image Processing, etc)

* Macro Recorder (Recording mode)
> Javascript Generator

## Modules
* Mouse
> Handling mouse status. 
Change cursor position, Button status (down, up), Process Click, etc.
`system.mouse.move(0,0);`

* Keyboard
> Handling Keyboard input.
`system.keyboard.input('a');`

* Screen?
> Capture Screen to Image object or etc.                   
`var image = screen.capture(100, 100, 500, 500); // [object Image]`

* Twitter?
> Access twitter.
`twitter.login();
twitter.write("Twit");`

* Extended
> Extended module. (etc)

## Macro Player running flow
1. Run NaMacro.exe
2. Load 'NaMacro.js' And Compile Javascript
3. Run function 'main()'
4. When called 'exit()' Program will be terminated.

