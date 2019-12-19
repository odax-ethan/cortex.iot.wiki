## The Basics
Cortex.iot is designed for you to build a system for any application.
In truth, Cortex.iot is a collection of systems working together to achieve a goal. It can simply be thought of as a pattern or a blueprint anyone can follow. 

### It has 3 main parts.
Hardware Network (hn) - System logic (si) - User Interface (ui)

The system Logic starts the system and monitors it while the hardware network will collecting information and return it to the system Logic. The user interface makes this system presentable to users. 

The hardware network is handled by [Firmata](https://github.com/firmata) via [Johnny-Five](http://johnny-five.io/). 

The system Logic is the most complex part - Containing a server/database / and all addition logic

The User interface is handled by [Marko.js](https://markojs.com/) - rendering any UI we want

These 3 systems sit on top of [Node.js](https://nodejs.org/en/).

## Let's get started

### First things First:
Install Node.js current LTS version. 
`$ node -v`
`$ npm -v`

You'll definitely want a text editor.
We would recommend [atom.io](https://atom.io/)
+ use a syntax package for [Marko](https://atom.io/packages/language-marko)

### First Real steps:



