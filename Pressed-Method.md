## Pressed Method
The pressed method can be called on any html element to trigger a function when the element has been clicked for a certain amount of time.

### Pressed Syntax
`element.pressed(time,callback);`

The time parameter specifies the amount of time before the function is called.

The callback parameter specifies the callback to be executed when the amount of time has been reached.

### Example Usage
`element.pressed(2000, exampleFunction);`