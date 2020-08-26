# Summary

This is a Unity framework for a simple slideshow that makes art-elements appear and disappear when the user clicks on a particular art asset

No coding is necessary for authoring the slideshow. The slideshow is driven by dragging the art assets into the inspector.

[Play Demo](https://www.jimu.net/Ariadnav/)

# Features

- Uses a data-driven script implemented in the Unity inspector
- Each step of the slideshow is configured with:
    - Spanish description of the step
    - English description of the step
    - Art assets visible in the step
    - Art asset that user must click on
    - Optional sound effect
- Button that toggles Spanish/English
- Individual art is shown or hidden as the user clicks through the slideshow

# Implementation Notes

The project consists of two scripts:

* `Clickable.cs` - Attached to art assets that must respond to clicks.  A collider is also required to detect the clicks.  The script passes a reference to the game object to it's parent `Panel` object so it can decide whether or not to advance the script

![Clickable Screenshot](https://github.com/jimu/Ariadnav/blob/master/Media/ss_clickable.png?raw=true)
* `Panel.cs` - Attached to a slide-show/lesson Object

A Panel GameObject holds all the information for the slideshow in the `Steps` data member:

![Panel Screenshot](https://github.com/jimu/Ariadnav/blob/master/Media/ss_panel1.png?raw=true)

`Steps` is an array of `Step` objects:

![Script Detail](https://github.com/jimu/Ariadnav/blob/master/Media/ss_panel2.png?raw=true)

Each `Step` stores:
1. notes for the content author's use. It is not used in the slideshow
2. Spanish description of the step which will be displayed to the user
3. English description of the step which will be displayed to the user if he clicks on the language toggle button
4. Optional sound effect to be played when the user clicks the correct art object
5. A list of art objects that should be visible during this step
6. Important: The **first** art object in the list is special.  By placing this object first, you are telling the framework that this is the thing the student must click on to advance the script.  For example, if the user must click on the TestTube GameObject, make sure it's the *first* GameObject in the list

## Other Notes

* Only art assets that need to be either hidden or clicked on need to be included in the steps. All other art can just be dragged onto the scene (like backgrounds or the face graphic)
* Save often

# Links

* [Play Demo](https://www.jimu.net/Ariadnav/)
* [Project repository](https://github.com/jimu/Ariadnav)
* [Documentation](https://github.com/jimu/Ariadnav/wiki) (this page)

# Important Unity productivity tips related to working with lists in the inspector:

* You can **drag an art asset to the step title** to quickly append one or more art assets to the list
![Drag here](https://github.com/jimu/Ariadnav/blob/master/Media/ss_drag.png)
* You can use the **right click context menu "Delete Array Element" to clear an element from the middle of the list**
![Context menu](https://github.com/jimu/Ariadnav/blob/master/Media/ss_array_insert.png?raw=true)
* Do this a second time to completely actually delete it from the list
* Use the **Duplicate Array Element" to insert an element anywhere in the list
* You can add multiple art assets by clicking the **Lock Icon** in the inspector so that the Panel you are working on will *stick* as you shift/control click multiple art objects

1. click this lock

![Click Lock](https://github.com/jimu/Ariadnav/blob/master/Media/ss_lock1.png?raw=true)

2. now the inspector is "pinned" to Panel78 and you can select multiple art assets.  Then drag them all to the Step object to append them all at once. This can be *a lot* faster than adding them one at a time.

![select many art assets. now you can drag them to Panel78](https://github.com/jimu/Ariadnav/blob/master/Media/ss_lock2.png?raw=true)

# Screenshot
![Screenshot](https://github.com/jimu/Ariadnav/blob/master/Media/screenshot.png)

