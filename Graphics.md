## Initiation
The GUI is initialized using `graphics.Init(width, height, window name)`
## Drawing
In the while loop, run one of the drawing functions and put `graphics.Update()` at the end of the loop.
## Functions and variables
* `isRunning()` - checks if the window has not been closed.
* `graphics.KeyLeft()` - checks if the left arrow was pressed.
* `graphics.KeyRight()` - checks if the right arrow was pressed.
* `graphics.KeyUp()` - checks whether the top arrow has been pressed.
* `graphics.KeyDown()` - checks if the down arrow was pressed.
* `graphics.SetFPS(n)` - changes the fps to n.
* `graphics.Update()` - refreshes the gui.
* `graphics.Close()` - closes the window.
* `graphics.DrawImage(x, y, "path/to/image.png")`  - Draw image from _path/to/image.png_ on _x,y_ coords.

## Examples
**Example 1 - _GUI hello world_**
```go
func main() {
    graphics.Init(800,800,"Ahoj")               //Init window
    graphics.SetFPS(60)                         //Set number of frames per second of GUI
    while isRunning() == true {                 //While window is not cancled
        graphics.DrawImage(100,100,"img.png")   //Draw image img.png on x = 100 and y = 100
        graphics.Update()                       //Update graphics
        }
    graphics.Close()                            //If window is cancled, close it
}
```

**Example 2 - _Moving the image with arrows_**
```go
func main() {
    graphics.Init(800,800,"Ahoj")
    graphics.SetFPS(60)
    var x = 100
    var y = 100
    while isRunning() == true {
        graphics.DrawImage(x,y,"img.png")
        if graphics.KeyRight() == true{
            x = x+2
           }
        if graphics.KeyLeft() == true{
            x = x-2
           }
        if graphics.KeyUp() == true{
            y = y-2
           }
        if graphics.KeyDown() == true{
            y = y+2
           }
        graphics.Update()
       }
    graphics.Close()
}
```