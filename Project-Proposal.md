## Background
[Kids](playkids.ch) is a mesmerizing short/interactive animation that allows you to control movement against crowds. little ones  is a similar game/animation that will allow users to interact in the same simple manner.

## Functionality & MVP
In little ones, you will be able to:
Use your *mouse to affect game objects
Inflict *varying behaviors and emotions to those around your cursor
Solve *puzzles utilizing these behaviors and emotions
In addition, this project will include:
An About modal describing the background of this app and how to move.
A production README

## Wireframes
This app will consist of a single screen for the animation/game and a hover over modal for instructions/about.
![wireframe.jpeg](https://github.com/airusk/little-ones/blob/master/wiki-assets/wireframe.jpg)
## Architecture and Technologies
This project will be implemented with the following technologies:
* `JavaScript` for game logic
* `NPM` to install packages
* `HTML5 Canvas` to render game animations and enable interactivity
* `Webpack` to bundle js files.

Besides the entry file, there will be a directory holding objects that will inherit from two main classes (objects and behaviors).
The instigator object will be the player interacting with their mouse while the receptors are non-playable objects. Both of which will inherit from behaviors and objects.

## Implementation Timeline
* Day 1: Setup all necessary Node modules, including getting webpack up and running and setting up a basic HTML5 Canvas animation. Write a basic entry file, webpack config, and be able to interact with canvas through path. Learn the basics of game loops/animations using vanilla JS. Goals for the day:
* Learn enough HTML5 Canvas to render an animation.
* Day 2: Setup the framework for objects to inherit behaviors. Create a couple different behaviors and link them to objects.
* Day 3: Enable user interactivity and create a control scheme.
* Day 4: Style the instigator and receptor objects. Create a few simple levels or sample behavior scenes.

## Bonus features
Depending on how development goes and how satisfying certain mechanics feel we could:
* Create and test levels utilizing each behavior
* Incorporate switching behaviors in the instigator

