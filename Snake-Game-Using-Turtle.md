# 1. Creating the Screen, Snake Head, and Apple
## 1.1 The Screen
For the screen, including all the basic steps for a turtle screen, we also need to use the `tracer()` function to get rid of the animation of the turtle.
```
screen = turtle.Screen()
screen.bgcolor('black')
screen.title('Snake Game')
screen.setup(width=500, height=500)
screen.tracer(0)
```

## 1.2 The Snake Head
In our game, instead of using the turtles to draw, we will mostly be using them as objects in our game. For the snake head, we need to create a turtle that moves instantly from one place to another.
```
head = turtle.Turtle()
head.speed(0)
head.shape('square')
head.color('Green')
head.penup()
head.goto(0, 0)
```

## 1.3 The Apple
Let's first create the apple similar to how we created the head.
```
apple = turtle.Turtle()
apple.speed(0)
apple.shape('square')
apple.color('Red')
apple.penup()
```

For the apple, we need it to appear randomly on the screen, so we will create the `draw_apple()` function. Since the size of the turtle is about 20 pixels, and the screen is 500 by 500, we need the turtle to appear where both the x and y coordinates are a random integer between -11 and 11 times 20.
```
def draw_apple():
    applex = random.randint(-11,11)*20
    appley = random.randint(-11,11)*20
    apple.goto(applex,appley)
```

Now, just add `draw_apple()` after `apple.penup()`.

## 1.4 `while` Loop
If you run the code, you will see that the apple and the head are not appearing, that is because we need to add a while loop with the line of code `screen.update()` at the end.
```
while True:
    screen.update()
```

# 2. Movement and Scoring
## 2.1 Arrow Keys
To make the turtle understand the keyboard, we have to use the `listen()` function. By typing `screen.listen()`, we now allow the screen to "listen" to our keyboard. Then, we can use `onkeyboardpress()`.
```
screen.listen()
screen.onkeypress(key_up, 'Up')
screen.onkeypress(key_down, 'Down')
screen.onkeypress(key_left, 'Left')
screen.onkeypress(key_right, 'Right')
```

Now, we need to create the `key_up()`, `key_down()`, `key_left()`, and `key_right()` functions. First, we will create the variable `direction`. This variable will store which direction the snake should go in. We will set it to `''` for now. Also, if the snake is going in a certain direction, we don't want it to go backward. For example, when the snake is going up and we press down, the snake shouldn't go down. Now, we can create our functions.
```
def key_up():
    global direction
    if direction != 'down':
        direction = 'up'
def key_down():
    global direction
    if direction != 'up':
        direction = 'down'
def key_left():
    global direction
    if direction != 'right':
        direction = 'left'
def key_right():
    global direction
    if direction != 'left':
        direction = 'right'
```

## 2.2 Moving the Head
Now we need to create a function to move the snake head. When the snake is going up, the y coordinate should change by a positive 20 each time, since that is the size of the head. When it is going down, y coordinate should change by a negative 20. Left means x change by a negative 20, and right means positive 20. We can achieve this by using the `setx()` and `sety()` functions. Also, we can create a variable `size` and set it to `20` to replace the 20's.
```
def move_head():
    if direction == 'up':
        head.sety(head.ycor() + size)
    if direction == 'down':
        head.sety(head.ycor() - size)
    if direction == 'left':
        head.setx(head.xcor() - size)
    if direction == 'right':
        head.setx(head.xcor() + size)
```

But where do we run this function? We want it to keep running as long as we don't change the direction, so we can place it in the while loop, after the `screen.update()`. We should also add a `time.sleep(0.15)` so it doesn't instantly move from one point. The `while` loop should now look like this:
```
while True:
    screen.update()
    move_head()
    time.sleep(0.15)
```

# 3. Scoring
## 3.1 The `score_function()` Function
For the scoring, we want to detect if the snake head is close to the apple, and we can do that by adding a line in the `while` loop and making it look like this:
```
while True:
    screen.update()
    if head.distance(apple) <=0:
         score_function()
    move_head()
    time.sleep(0.15)
```

We also need a variable `score` and set it to `0`. This variable will contain the score of the player.

Now, we can create the `score_function()`. If we score, we have to write the score, move the apple to a different place, and create a new snake part.
```
def score_function():
    global score
    draw_apple()
    draw_snake()
    score+=1
    change_score(score)
```

## 3.2 Showing the Score
We want our player to see his/her score at the right-top corner. To do that, we need to create a new turtle that writes the score and a function that makes the turtle change the score everytime. First, let's create the turtle.
```
score_turtle = turtle.Turtle()
score_turtle.speed(0)
score_turtle.color('White')
score_turtle.penup()
```

Next, in the function, we want the turtle to clear everything, go to the correct position, and write the current score.
```
def change_score(s):
    score_turtle.goto(100,210)
    score_turtle.clear()
    string = 'Score: {}'.format(score)
    score_turtle.write(string,font=('Arial',20,'bold'))
    score_turtle.hideturtle()
```

## 3.3 Drawing the Snake Body
First, we need to create an empty list that will contain each part of the snake so we can access it later. Let's name the list `snake` and set it to `[]` to make it empty. Now, add the line of code `snake.append(head)` after the code that creates the snake head. 

In our function for drawing the snake, we need to create a new snake part and then add the part to the list `snake`
```
def draw_snake():
    snake_body = turtle.Turtle()
    snake_body.speed(0)
    snake_body.shape('square')
    snake_body.color('Green')
    snake_body.penup()
    snake_body.goto(0, 0)
    snake.append(snake_body)
```

## 3.4 Moving the Snake Body
Now we need to make the rest of the body follow the head. To make the snake move, we need to create a list with all the positions of the snake parts, then move all the snake parts to the position of the previous snake part. To first get all the positions, we can do this:
```
def move_body():
    positions = []
    for i in snake:
        x = i.xcor()
        y = i.ycor()
        positions.append({'x': x, 'y': y})
```

Now, we just need each part (except the head) to go to the position of the previous part.
```
    for i in range(1,len(snake)):
        snake[i].goto(positions[i-1]['x'],positions[i-1]['y'])
```

Now, we add this to the while loop.
```
while True:
    screen.update()
    if head.distance(apple) <=0:
        score_function()
    move_body()
    move_head()
    time.sleep(0.15)
```

# 4. Collision
## 4.1 While Loop
We need a function to test for collision and place it in the while loop. If there is collision, we need to break out of the while loop. So, we can edit the while loop to look like this:
```
while True:
    screen.update()
    if head.distance(apple) <=0:
        score_function()
    move_body()
    move_head()
    if check_collision():
        break
    time.sleep(0.15)
```

Now, at the end, after the while loop, add `screen.mainloop()`. (This is AFTER the while loop, not part of the while loop)

## 4.2 Check Collision Function
There are two types of collisions, if the snake collides with itself, or if the snake collides with the border. Inside the function, we will create the variable `collision` and set it to `False`. Then we will test for collision. If there is collision, it becomes `True`, if there isn't, it stay `False`. Then we return the variable. Let's first create the function.
```
def check_collision():
    global direction
    collision = False
    return collision
```

Next, let's code the first type of collision: hitting the wall.
```
def check_collision():
    global direction
    collision = False
    if head.xcor() < -240 or head.xcor() > 240 or head.ycor() < -240 or head.ycor() > 240:
        collision = True
    return collision
```

Next, let's add the second type of collision: hitting itself.
```
def check_collision():
    global direction
    collision = False
    if head.xcor() < -240 or head.xcor() > 240 or head.ycor() < -240 or head.ycor() > 240:
        collision = True
    for i in range(1,len(snake)):
        if head.xcor() == snake[i].xcor() and head.ycor() == snake[i].ycor():
            collision = True
    return collision
```

But there is one more thing we need to do: if there is collision, we have to write "GAME OVER" using a new turtle. So, let's do that.
```
def check_collision():
    global direction
    collision = False
    if head.xcor() < -240 or head.xcor() > 240 or head.ycor() < -240 or head.ycor() > 240:
        collision = True
    for i in range(1,len(snake)):
        if head.xcor() == snake[i].xcor() and head.ycor() == snake[i].ycor():
            collision = True
    if collision == True:
        direction = ''
        time.sleep(1)
        over = turtle.Turtle()
        over.speed(0)
        over.penup()
        over.goto(-170,0)
        over.color('White')
        over.write('GAME OVER',font=('Arial',40,'bold'))
        over.hideturtle
    return collision
```

# 5. Entire Code
```
import turtle
import time
import random

screen = turtle.Screen()
screen.bgcolor('black')
screen.title('Snake Game')
screen.setup(width=500, height=500)
screen.tracer(0)

snake = []                              # This list stores all the turtles that create each snake part.
score = 0                               # This is the score.
size = 20                               # The size of the apple and the snake.
direction = ''                          # This is going to store which key and direction.

def key_up():
    global direction
    if direction != 'down':
        direction = 'up'
def key_down():
    global direction
    if direction != 'up':
        direction = 'down'
def key_left():
    global direction
    if direction != 'right':
        direction = 'left'
def key_right():
    global direction
    if direction != 'left':
        direction = 'right'

def move_head():
    if direction == 'up':
        head.sety(head.ycor() + size)
    if direction == 'down':
        head.sety(head.ycor() - size)
    if direction == 'left':
        head.setx(head.xcor() - size)
    if direction == 'right':
        head.setx(head.xcor() + size)

def draw_apple():
    applex = random.randint(-11,11)*20
    appley = random.randint(-11,11)*20
    apple.goto(applex,appley)

def draw_snake():
    snake_body = turtle.Turtle()
    snake_body.speed(0)
    snake_body.shape('square')
    snake_body.color('Green')
    snake_body.penup()
    snake_body.goto(0, 0)
    snake.append(snake_body)

def change_score(s):
    score_turtle.goto(100,210)
    score_turtle.clear()
    string = 'Score: {}'.format(score)
    score_turtle.write(string,font=('Arial',20,'bold'))
    score_turtle.hideturtle()

def score_function():
    global score
    draw_apple()
    draw_snake()
    score+=1
    change_score(score)

def move_body():
    positions = []
    for i in snake:
        x = i.xcor()
        y = i.ycor()
        positions.append({'x': x, 'y': y})
    for i in range(1,len(snake)):
        snake[i].goto(positions[i-1]['x'],positions[i-1]['y'])

def check_collision():
    global direction
    collision = False
    if head.xcor() < -240 or head.xcor() > 240 or head.ycor() < -240 or head.ycor() > 240:
        collision = True
    for i in range(1,len(snake)):
        if head.xcor() == snake[i].xcor() and head.ycor() == snake[i].ycor():
            collision = True
    if collision == True:
        direction = ''
        time.sleep(1)
        over = turtle.Turtle()
        over.speed(0)
        over.penup()
        over.goto(-170,0)
        over.color('White')
        over.write('GAME OVER',font=('Arial',40,'bold'))
        over.hideturtle
    return collision

head = turtle.Turtle()
head.speed(0)
head.shape('square')
head.color('Dark Green')
head.penup()
head.goto(0, 0)
snake.append(head)

apple = turtle.Turtle()
apple.speed(0)
apple.shape('square')
apple.color('Red')
apple.penup()
draw_apple()

score_turtle = turtle.Turtle()
score_turtle.speed(0)
score_turtle.color('White')
score_turtle.penup()
change_score(0)

screen.listen()
screen.onkeypress(key_up, 'Up')
screen.onkeypress(key_down, 'Down')
screen.onkeypress(key_left, 'Left')
screen.onkeypress(key_right, 'Right')

while True:
    screen.update()
    if head.distance(apple) <=0:
        score_function()
    move_body()
    move_head()
    if check_collision():
        break
    time.sleep(0.15)

screen.mainloop()
```