## Setting Up the Buttons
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
## Creating the `mark` Function
This is the function that runs when we press a button. First, we need to have a variable `turn` and set it to `0`. When we run the `mark` function, we want it to place an "X" or "O" on the board depending on whose turn is it. 

We also need a variable `game` which will be set to `True`. This variable will be set to `False` once the game is over, and the `mark` function would prevent placing marks any further. 

Another thing we need to do is to create a list with nine empty strings. Each empty string is reflecting a button. When a button gets filled, its respective string on the list will also be filled, and later, we can create the `winner_check` function to announce who won according to the list.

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
    else:
        if game == False:
            messagebox.showinfo('showinfo','Game over! Start a new game.')
        elif b['text'] != ' ':                   # If the box is not empty
            messagebox.showinfo('showinfo','This box is occupied!')
```