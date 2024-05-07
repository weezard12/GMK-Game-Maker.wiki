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

usage:`goto {mark point};

example:
```javascript
mark loop_start;
print("this is an infinite loop!");
goto loop_start;
```

execution check order: 2

Note: needs to be changed to a console object to improve commands execution.

### **** (CMM - )


usage:``

example:
`print("hello world");`

execution check order: 2

Note: needs to be changed to a console object to improve commands execution.