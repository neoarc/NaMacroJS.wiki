Welcome to the NaMacro wiki!

# NaMacro

## About
NaMacro(NeoarcMacro) is simple macro Program using Google V8 Javascript Engine.
The process focuses on an easily extensible, Editable by the developers.

## Features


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

## Running Flow
1. Run NaMacro.exe
2. Load 'NaMacro.js' And Compile Javascript
3. Run function 'main()'
4. When called 'exit()' Program will be terminated.

