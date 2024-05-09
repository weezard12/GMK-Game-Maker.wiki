# Syntax for the IS5 programming language.

## basic commands:

### **print** (CMM - print)
adds value to the console - (CONSOLE scratch list).

usage:
`print({value});`

example:
```javascript
print("hello world");`
```
execution check order: 2

Note: needs to be changed to a console object to improve commands execution.
***
### **delete** (CMM - delete)
deletes the object (deletes the scratch clone)

usage:`delete;`

example:
```javascript
delete;
```

execution check order: last

Note: needs to clear the stack memory of the object when deleted.
***
### **mark** (COMPILED)
marks a point where a goto command can go.

usage:`mark {mark name};`

example:
```javascript
mark loop_start;
print("this is an infinite loop!");
goto loop_start;
```

***

### **goto** (CMM - goto)
sets the current line that the object will execute to a specific line.

usage:`goto {mark point};`

example:
```javascript
mark loop_start;
print("this is an infinite loop!");
goto loop_start;
```



### **** (CMM - )


usage:``

example:
`print("hello world");`

execution check order: 2

Note: needs to be changed to a console object to improve commands execution.

## **loops:**
### for (COMPILED)
loops a value times on scope.

usage: `for {var name} in range({value}){};`

example:
```javascript
for i in range(10){
print(i);
}
```
###**while** - (COMPILED)
loops until the value is true.

usage: `while({value}){};`

example:
```javascript
private var i (0);
while(i<10){
print(i);
}
```

## **input**
### **info** - (CMM - info)
gets the info on mouse and keyboard states.

keyboard:
* key_pressed

example:
```javascript
if(info key_pressed("d")){
print("d key pressed");
};
```
mouse:
* `mouse_x`
* `mouse_y`
* `mouse_touch`
* `mouse_click`

## colliders built in functions:
### collides
true if collides with any collider.

***

### collidestag
true if collides with collider that have specific tag.

example:
```javascript
private bcollider hitbox (new bcollider(this));
if(hitbox.collidestag("some_collider_tag")){
print("collision);
}
```

***
### remove
clear the collider from stack and collision detection list.