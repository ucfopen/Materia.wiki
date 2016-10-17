# Purpose

This wiki will temporarily keep track of the weird nonsense that we've discovered individually while working out javascript unit testing.

# Format

## Brief Description of Problem

### Problem

Description of problem.

### Solution

Description of solution.

### Location of Example

Where an example of the solution can be found.

Example:

## Prove She's a Witch

### Problem

A witch turned me into a newt.

### Solution

I got better.

### Location of Example

Camelot.

# List

## Multiple Controllers Per Module

### Problem

In a lot of our widgets we use a single module, for example a single module `widgetName` and multiple controllers `playerCtrl` and `creatorCtrl`. However in many cases we define the module immediately before defining the controllers, or in other words we define the module both in the player controller file and in the creator controller file. Normally this is fine, as only one of these files is loaded at any given time. However in the context of unit testing our code, both files are used simultaneously.

This is problematic due to the module being defined once, then a controller being defined, then the module being defined again, then another controller being defined. This way, the first controller is lost after the module is defined the second time.

### Solution

Splitting Angular components into their own files, such as a `main.js` file that contains the module's initial definition rather than defining the module in both the player and creator controller files. This way we can define the module once and define each controller independently. This requires a change to the script inclusion blocks in the player and creator .html files, but it allows us to test both the creator and the player together without any issues.

### Location of Example

[git@clu.cdl.ucf.edu:materia/hello-world-widget.git](git@clu.cdl.ucf.edu:materia/hello-world-widget.git), `self-testing` branch. See specifically `player.html`, `src/modules/main.coffee`, `src/controllers/player.coffee`, and `tests/test.js`.