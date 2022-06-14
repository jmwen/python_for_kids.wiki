# Basic Calculator Using Tkinter
## 1. Creating the buttons on the grid.
First, I had a layout of where I wanted my buttons to be, then created the buttons with no code inside.
![image](https://user-images.githubusercontent.com/12679507/173670918-e27ecfae-edfd-47ca-9db1-77649289b80e.png)
```
# Buttons
Button(window, text="+",height=1, width=7).grid(row=2,column=3)
Button(window, text="-",height=1, width=7).grid(row=3,column=3)
Button(window, text="*",height=1, width=7).grid(row=4,column=3)
Button(window, text="/",height=1, width=7).grid(row=5,column=3)
Button(window, text=".",height=1, width=7).grid(row=5,column=0)
Button(window, text="0",height=1, width=7).grid(row=5,column=1)
Button(window, text="=",height=1, width=7).grid(row=5,column=2)
Button(window, text="1",height=1, width=7).grid(row=4,column=0)
Button(window, text="2",height=1, width=7).grid(row=4,column=1)
Button(window, text="3",height=1, width=7).grid(row=4,column=2)
Button(window, text="4",height=1, width=7).grid(row=3,column=0)
Button(window, text="5",height=1, width=7).grid(row=3,column=1)
Button(window, text="6",height=1, width=7).grid(row=3,column=2)
Button(window, text="7",height=1, width=7).grid(row=2,column=0)
Button(window, text="8",height=1, width=7).grid(row=2,column=1)
Button(window, text="9",height=1, width=7).grid(row=2,column=2)
Button(window, text="Clear",height=1, width=7).grid(row=1,column=3)
```
## 2. Creating the entry box.
Next, I created the entry box and created a StringVar() to put inside the entry box.
```
equation = StringVar()
# Entry Box
Entry(window, textvariable=equation).grid(columnspan=3, ipadx=25, row=1)
```
## 3. Code for the buttons.
For the numbers, operations, and decimal, I used the same function. For all of these buttons, we are adding a string to the end of the string so far in the entry box. So I first created an empty string.
```
expression = ''

def number_clicked(num):
    global expression
    expression = expression + str(num)
    equation.set(expression)
```
For the "equal" button, I created a function that uses the function eval(). I also used "try:" and "except:" to make the calculator show "error" when something goes wrong.
```
def equal():
    global expression
    expression = equation.get()
    try:
        total = str(eval(expression))
        equation.set(total)
        expression = total
    except:
        equation.set("error")
        expression = ""
```
For the "clear" button, I created a function to clear everything in the variable "equation" and the variable "expression".
```
def clear():
    global expression
    expression = ""
    equation.set("")
```
## 4. Entire Code
```
from tkinter import *
window = Tk()
window.title("Calculator")

expression = ''
equation = StringVar()

def number_clicked(num):
    global expression
    expression = expression + str(num)
    equation.set(expression)
def equal():
    global expression
    expression = equation.get()
    try:
        total = str(eval(expression))
        equation.set(total)
        expression = total
    except:
        equation.set("error")
        expression = ""
def clear():
    global expression
    expression = ""
    equation.set("")
Button(window, text="+",command=lambda:number_clicked("+"),height=1, width=7).grid(row=2,column=3)
Button(window, text="-",command=lambda:number_clicked("-"),height=1, width=7).grid(row=3,column=3)
Button(window, text="*",command=lambda:number_clicked("*"),height=1, width=7).grid(row=4,column=3)
Button(window, text="/",command=lambda:number_clicked("/"),height=1, width=7).grid(row=5,column=3)
Button(window, text=".",command=lambda:number_clicked("."),height=1, width=7).grid(row=5,column=0)
Button(window, text="0",command=lambda:number_clicked("0"),height=1, width=7).grid(row=5,column=1)
Button(window, text="=",command=equal,height=1, width=7).grid(row=5,column=2)
Button(window, text="1",command=lambda:number_clicked("1"),height=1, width=7).grid(row=4,column=0)
Button(window, text="2",command=lambda:number_clicked("2"),height=1, width=7).grid(row=4,column=1)
Button(window, text="3",command=lambda:number_clicked("3"),height=1, width=7).grid(row=4,column=2)
Button(window, text="4",command=lambda:number_clicked("4"),height=1, width=7).grid(row=3,column=0)
Button(window, text="5",command=lambda:number_clicked("5"),height=1, width=7).grid(row=3,column=1)
Button(window, text="6",command=lambda:number_clicked("6"),height=1, width=7).grid(row=3,column=2)
Button(window, text="7",command=lambda:number_clicked("7"),height=1, width=7).grid(row=2,column=0)
Button(window, text="8",command=lambda:number_clicked("8"),height=1, width=7).grid(row=2,column=1)
Button(window, text="9",command=lambda:number_clicked("9"),height=1, width=7).grid(row=2,column=2)
Button(window, text="Clear",command=clear,height=1, width=7).grid(row=1,column=3)

Entry(window, textvariable=equation).grid(columnspan=3, ipadx=25, row=1)
window.mainloop()
```