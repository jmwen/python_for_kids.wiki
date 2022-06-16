## 1. Setting Up the Buttons
First, I set up all the buttons and placed them using the `.grid()` function. 
```
font = ('Helvetica',20,'bold')
NW = Button(Game, text=' ', width=4, height=2, font = font)
NW.grid(row=0,column=0)
N = Button(Game, text=' ', width=4, height=2, font = font)
N.grid(row=0,column=1)
NE = Button(Game, text=' ', width=4, height=2, font = font)
NE.grid(row=0,column=2)
W = Button(Game, text=' ', width=4, height=2, font = font)
W.grid(row=1,column=0)
Center = Button(Game, text=' ', width=4, height=2, font = font)
Center.grid(row=1, column=1)
E = Button(Game, text=' ', width=4, height=2, font = font)
E.grid(row=1,column=2)
SW = Button(Game, text=' ', width=4, height=2, font = font)
SW.grid(row=2,column=0)
S = Button(Game, text=' ', width=4, height=2, font = font)
S.grid(row=2,column=1)
SE = Button(Game, text=' ', width=4, height=2, font = font)
SE.grid(row=2,column=2)
```
## 2. Creating the `mark()` Function
This is the function that runs when we press a button. First, we need to have a variable `turn` and set it to `0`. When we run the `mark()` function, we want it to place an "X" or "O" on the board depending on whose turn is it. 

We also need a variable `game` which will be set to `True`. This variable will be set to `False` once the game is over, and the `mark()` function would prevent placing marks any further. 

Another thing we need to do is to create a list with nine empty strings. Each empty string is reflecting a button. When a button gets filled, its respective string on the list will also be filled, and later, we can create the `winner_check()` function to announce who won according to the list.

Now, we can start creating our function.
```
turn = 0
game = True
state = ['','','','','','','','','']
def mark(b,n):
    global turn, game state
    if b['text'] == ' ' and game == True:        # If the button is empty and the game is still active.
        if turn % 2 == 0:
            b['text'] = 'O'
            state[n-1] = 'O'
            turn += 1
            winner_check('O')
        elif turn % 2 == 1:
            b['text'] = 'X'
            state[n-1] = 'X'
            turn += 1
            winner_check('X')
```
Great! Now we can mark our buttons!

But what if the game is already over? Or what if the box is occupied? We can change that by adding code that detects if `game == False` and `b['text'] != 0]`
```
    else:
        if game == False:
            messagebox.showinfo('showinfo','Game over! Start a new game.')
        elif b['text'] != ' ':
            messagebox.showinfo('showinfo','This box is occupied!')
```
But what if the game ends in a draw? The `winner_check()` function only checks for winners, we need to add something that will make `game` equal to `False` once all boxes are filled.
```
    if turn > 8 and game == True:
        messagebox.showinfo('showinfo','The match was a Draw')
        game = False
```
## 3. Creating the `winner_check()` Function
First, we need to create a list with all the possible winning outcomes.
```
winner = [[0,1,2], [3,4,5], [6,7,8], [0,3,6], [1,4,7], [2,5,8],
[0,4,8], [2,4,6]]
```
Great! Now we just need to check if any of these appears in `state`, and we can create our function!
```
def winner_check(player):
    global winner, state
    for i in winner:
        if((state[i[0]] == player) and (state[i[1]] == player) and (state[i[2]] == player)):
            string = '{} won!'.format(player)
            messagebox.showinfo('showinfo',string)
            game = False
```
## 4. Extra: Creating the "New Game" Button
First, we need to create a button that says "New Game".
```
Button(Game, text='New Game', command=new_game).grid(row=3, column=1)
```
The function is going to replace all of the 9 buttons with empty text, but instead of writing nine lines of code, I can just create a list with all the buttons.
```
buttons = [NW, N, NE, W, Center, E, SW, S, SE]
```
Now we can start creating the function.
```
def new_game():
    global state,game,turn,buttons
    turn = 0
    state = ['','','','','','','','','']
    game = True
    for b in buttons:
        b['text'] = ' '
```
## 5. Entire Code
```
from tkinter import *
from tkinter import messagebox
Game = Tk()
Game.title("Tic Tac Toe")
turn = 0
state = ['','','','','','','','','']
winner = [[0,1,2], [3,4,5], [6,7,8], [0,3,6], [1,4,7], [2,5,8],
[0,4,8], [2,4,6]]
game = True

def winnercheck(player):
    global state,winner,game
    for i in winner:
        if((state[i[0]] == player) and (state[i[1]] == player) and (state[i[2]] == player)):
            string = '{} won!'.format(player)
            messagebox.showinfo('showinfo',string)
            game = False

def mark(b,n):
    global turn, state, game
    if b['text'] == ' ' and game == True:
        if turn % 2 == 1:
            b['text'] = 'X'
            turn += 1
            state[n-1] = 'X'
            winnercheck('X')
        elif turn % 2 == 0:
            b['text'] = 'O'
            turn += 1
            state[n-1] = 'O'
            winnercheck('O')
    else:
        if game == False:
            messagebox.showinfo('showinfo','Game over! Start a new game.')
        elif b['text'] != ' ':
            messagebox.showinfo('showinfo','This box is occupied!')
    if turn > 8 and game == True:
        messagebox.showinfo('showinfo','The match was a Draw')
        game = False

font = ('Helvetica',20,'bold')
NW = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(NW,1))
NW.grid(row=0,column=0)
N = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(N,2))
N.grid(row=0,column=1)
NE = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(NE,3))
NE.grid(row=0,column=2)
W = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(W,4))
W.grid(row=1,column=0)
Center = Button(Game, text=' ', width=4, height=2, font=font,command = lambda: mark(Center,5))
Center.grid(row=1, column=1)
E = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(E,6))
E.grid(row=1,column=2)
SW = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(SW,7))
SW.grid(row=2,column=0)
S = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(S,8))
S.grid(row=2,column=1)
SE = Button(Game, text=' ', width=4, height=2, font = font,command = lambda: mark(SE,9))
SE.grid(row=2,column=2)

buttons = [NW, N, NE, W, Center, E, SW, S, SE]

def new_game():
    global state,game,turn,buttons
    turn = 0
    state = ['','','','','','','','','']
    game = True
    for b in buttons:
        b['text'] = ' '

Button(Game, text='New Game', command=new_game).grid(row=3, column=1)

Game.mainloop()
```