1. Make new project. First project.

2. Add Child Node. Search and add label. (In general, we want to add a node specifically for this purpose. we will see why in a moment.)

3. Change the Text property to Hello Godot.

4. Play the scene and ...  okay, save the scene and then play.

5. Set the main scene -- Project>Project Settings. Application>Run>Scene

## Make a script

extends Label

var accum = 0

func _process(delta):
    accum += delta
    text = str(accum) # 'text' is a built-in label property.

### events

First, a look at the editor way...
Add a panel and button. 
Right click node and attach script

Select the button in the scene tree and select the NOde tab (on the right). Make sure Signals is selected.
Click Connect at the bottom of the screen. Connection creation dialog

Now for the script:
Open the Panel script

in _ready: get_node("Button")

``` Python
func _ready():
	get_node("Button").connect("pressed", self, "_on_Button_pressed")


# Called every frame. 'delta' is the elapsed time since the previous frame.
#func _process(delta):
#	pass

func _on_Button_pressed():
	get_node("Label").text = "Hello!"
```
A common misunderstanding regarding this tutorial is how get_node(path) works. For a given node, get_node(path) searches its immediate children. In the above code, this means that Button must be a child of Panel. If Button were instead a child of Label, the code to obtain it would be:


### Visual scripting
Add a script to a node using the button at the top of the hierarchy.

From the Members panel select an override function to add. Override the _ready() function. A Function node will appear in the editor. The VS editor will also add a Return node. (_ready does not.) 




Resources:
GDScript: https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_basics.html#doc-gdscript
Visual scripting: https://docs.godotengine.org/en/stable/getting_started/scripting/visual_script/getting_started.html 
https://www.youtube.com/watch?v=m2j-JNLCoG8

3D Tilemaps: https://www.youtube.com/watch?v=jD04Tua191Q

