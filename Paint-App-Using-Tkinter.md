## 1. Creating the Canvas
First, we need to make sure that the canvas fills the whole entire screen once the program is running, so to do that, we can use `screen.state("zoomed")` to automatically make the window fill the screen. Then, we can use `screen.rowconfigure(0,weight=1)` and `screen.columnconfigure(0,weight=1)` to automatically make 0, 0 of the grid take up the screen.

To make the canvas, all we need to do is to type the following.
```
canvas = Canvas(screen, background="white")
canvas.grid(row=0,column=0,sticky="NSEW")
```

## 2. Drawing
### 2.1 Creating the Shape Menu
To start drawing, we first need a menu to choose which shape we are drawing. To create the shape menu, we first need a main menu to put it on. We can do that by doing `main = Menu(screen)`. Then, we create a menu from the main menu by doing `shape_menu = Menu(main)`. We add the shape menu onto the main menu by typing `main.add_cascade(label="Draw Options",menu = shape_menu)`. We can create the choices from the shape menu by typing the following.
```
shape_menu.add_command(label="Pen", command=lambda: shape(1))
shape_menu.add_command(label="Line", command=lambda: shape(2))
shape_menu.add_command(label="Square", command=lambda: shape(3))
shape_menu.add_command(label="Circle", command=lambda: shape(4))
```

In the end, remember to configure the main menu by typing `screen.config(menu=main)`.

### 2.2 The `shape()` Function
There are 4 choices, "Pen", "Line", "Square", and "Circle".

For "Pen", we need the <B1-Motion> bind so the program will keep drawing if left-click is pressed. For the other three, we need the <ButtonRelease-1> so the program wouldn't draw until left-click is pressed and then released.

So now, we can write the code:

```
def shape(choice):
    if choice == 1:
        canvas.unbind("<ButtonRelease-1>")
        canvas.bind("<B1-Motion>",draw_line)
    elif choice == 2:
        canvas.unbind("<B1-Motion>")
        canvas.bind("<ButtonRelease-1>",draw_line)
    elif choice == 3:
        canvas.unbind("<B1-Motion>")
        canvas.bind("<ButtonRelease-1>",draw_square)
    else:
        canvas.unbind("<B1-Motion>")
        canvas.bind("<ButtonRelease-1>",draw_circle)
```

### 2.3 Mouse Position
We need to know the mouse position to know where to begin and end the drawings. We need another bind to make note of the x and y of the mouse when it left clicks. We can do that by typing `canvas.bind('<Button-1>',position)`. We also need to create the variables `x` and `y`, let's make them both `0` for now. To create the function, we can write:
```
def position(event):
global x,y
x,y = event.x,event.y
```

### 2.4 The `draw_line()`, `draw_square()`, and `draw_circle()` Functions
Before we make any of these functions, we need the variables `outline`, `fill`, and `size_num`. The `outline` will be what the color of the outline is of the shapes, let's make it `'black'` for now. The `fill` will be the fill color of the shapes, let's make it `None`. The `size_num` will be the size of the shapes, and let's make it `1`. Now, we can create the `draw_line()` function. We can do it by using the `create_line()` provided by Tkinter:
```
def draw_line(event):
    global x,y,size_num,outline
    canvas.create_line((x,y,event.x,event.y),fill=outline, width = size_num)
    x,y = event.x,event.y
```

To make the `draw_square` function, we do the same thing, except we use `create_rectangle()` and we have to use the variable `fill`.
```
def draw_square(event):
    global x,y,size_num, outline, fill
    canvas.create_rectangle((x,y,event.x,event.y),outline=outline, fill=fill, width = size_num)
    x,y = event.x,event.y
```

For the `draw_circle` function, we just change the `create_rectangle()` to `create_oval()`.
```
def draw_circle(event):
    global x,y,size_num,outline,fill
    canvas.create_oval((x,y,event.x,event.y),outline=outline, fill=fill, width=size_num)
    x,y=event.x,event.y
```

## 3. Creating the Size Menu
For the size menu, we do the same thing as what we did with the shape menu to add it to the main.
```
size_menu = Menu(main)
main.add_cascade(label="Size",menu=size_menu)
```

Next, we create the choices for the menu.
```
size_menu.add_command(label="1", command=lambda: size(1))
size_menu.add_command(label="5", command=lambda: size(5))
size_menu.add_command(label="10", command=lambda: size(10))
size_menu.add_command(label="15", command=lambda: size(15))
size_menu.add_command(label="20", command=lambda: size(20))
size_menu.add_command(label="25", command=lambda: size(25))
size_menu.add_command(label="30", command=lambda: size(30))
```

Now, for the function, we just need for it to change the variable `size_num`.
```
def size(choice):
    global size_num
    size_num = choice
```

## 4. Creating the Color Menu
For the color menu, we add it to the main the same way as the previous two.
```
color_menu = Menu(main)
main.add_cascade(label="Color",menu=color_menu)
```

Now, the options.
```
color_menu.add_command(label="Outline Color", command=lambda: color(1))
color_menu.add_command(label="Fill Color", command=lambda: color(2))
color_menu.add_command(label="Background Color", command=lambda: color(3))
```

For the function, depending on the choice, we can use the `colorchooser.askcolor()` function from Tkinter to pull up the color choosing menu then change `outline`, `fill`, or `canvas["background"]`.
```
def color(choice):
    global outline, fill
    chosen_color = colorchooser.askcolor(title = "Choose Color")
    if choice == 1:
        outline = chosen_color[1]
    elif choice == 2:
        fill = chosen_color[1]
    elif choice == 3:
        canvas["background"] = chosen_color[1]
```

## 5. Clearing the Canvas
For this, we are going to create a menu with only one option: Clear.
```
clear_menu = Menu(main)
main.add_cascade(label="Clear", menu=clear_menu)
clear_menu.add_command(label="Clear", command=clear)
```

Now, for the function, we just need to write `canvas.delete("all")` then set `outline` to `'black'`, `fill` to `None`, and `canvas["background"]` to `'white'`.
```
def clear():
    global outline, fill
    canvas.delete("all")
    canvas["background"] = "white"
    outline = "black"
    fill = None
```

## 6. Entire Code
```
from tkinter import *
from tkinter import colorchooser
x, y = 0,0
fill = None
outline = "black"
size_num = 1

screen = Tk()
screen.title("Paint Application")
screen.state("zoomed")
screen.rowconfigure(0, weight = 1)
screen.columnconfigure(0, weight = 1)

canvas = Canvas(screen, background = "white")
canvas.grid(row = 0, column = 0, sticky = "NSEW")

def draw_line(event):
    global x, y, size_num, outline
    canvas.create_line((x, y, event.x, event.y), fill = outline, width = size_num)
    x, y = event.x, event.y

def draw_square(event):
    global x, y, size_num, outline, fill
    canvas.create_rectangle((x, y, event.x, event.y), outline = outline, fill = fill, width = size_num)
    x, y = event.x, event.y

def draw_circle(event):
    global x, y, size_num, outline, fill
    canvas.create_oval((x, y, event.x, event.y), outline = outline, fill = fill, width = size_num)
    x, y=event.x, event.y

def shape(choice):
    if choice == 1:
        canvas.unbind("<ButtonRelease-1>")
        canvas.bind("<B1-Motion>", draw_line)
    elif choice == 2:
        canvas.unbind("<B1-Motion>")
        canvas.bind("<ButtonRelease-1>", draw_line)
    elif choice == 3:
        canvas.unbind("<B1-Motion>")
        canvas.bind("<ButtonRelease-1>", draw_square)
    else:
        canvas.unbind("<B1-Motion>")
        canvas.bind("<ButtonRelease-1>", draw_circle)

def size(choice):
    global size_num
    size_num = choice

def color(choice):
    global outline, fill
    chosen_color = colorchooser.askcolor(title = "Choose Color")
    if choice == 1:
        outline = chosen_color[1]
    elif choice == 2:
        fill = chosen_color[1]
    elif choice == 3:
        canvas["background"] = chosen_color[1]

def clear():
    global outline, fill
    canvas.delete("all")
    canvas["background"] = "white"
    outline = "black"
    fill = None

def position(event):
    global x, y
    x, y = event.x, event.y

canvas.bind("<Button-1>", position)

main = Menu(screen)

shape_menu = Menu(main)
main.add_cascade(label = "Draw Options", menu = shape_menu)
shape_menu.add_command(label="Pen", command=lambda: shape(1))
shape_menu.add_command(label="Line", command=lambda: shape(2))
shape_menu.add_command(label="Square", command=lambda: shape(3))
shape_menu.add_command(label="Circle", command=lambda: shape(4))

size_menu = Menu(main)
main.add_cascade(label="Size", menu=size_menu)
size_menu.add_command(label="1", command=lambda: size(1))
size_menu.add_command(label="5", command=lambda: size(5))
size_menu.add_command(label="10", command=lambda: size(10))
size_menu.add_command(label="15", command=lambda: size(15))
size_menu.add_command(label="20", command=lambda: size(20))
size_menu.add_command(label="25", command=lambda: size(25))
size_menu.add_command(label="30", command=lambda: size(30))

color_menu = Menu(main)
main.add_cascade(label="Color", menu=color_menu)
color_menu.add_command(label="Outline Color", command=lambda: color(1))
color_menu.add_command(label="Fill Color", command=lambda: color(2))
color_menu.add_command(label="Background Color", command=lambda: color(3))

clear_menu = Menu(main)
main.add_cascade(label="Clear", menu=clear_menu)
clear_menu.add_command(label="Clear", command=clear)

screen.config(menu=main)

screen.mainloop()
```