## Confirm
The confirm component can be used with the clarifyConfirm function to create a confirmation box.

### Confirm Syntax
`clarifyConfirm(htmlContent, confirmed, rejected);`  

The htmlContent parameter specifies the html content of the confirm box.

The confirmed parameter is a callback function which is called when the confirmation button is pressed.

The rejected parameter is a callback function which is called when the rejection button is pressed or when the confirmation dialog is closed.

### Example Usage
`clarifyConfirm("<h1>Yes or no?</h1>",confirmedFunction, rejectedFunction);`