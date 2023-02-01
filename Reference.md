## ``guestyTokenization.render(options)``

Renders the Guesty Tokenization form in the provided container element.
The form is rendered in an iframe to ensure PCI compliance.

Returns a Promise that resolves after the iframe is loaded or rejects if the iframe fails to load.

### options

- ``containerId`` (required) - the id of the container element to render the iframe in
- ``providerId`` (required) - the id of the payment provider to render the form for
- ``onStatusChange`` (optional)

A callback function to be called when the validity of the form changes. Boolean value will be passed as an argument

```js
const onStatusChange = (isValid) => {
  // process value
}
```

- ``styles`` (optional) - an object containing style variables to be applied to the form

| Variable                    | Description                                               |
|-----------------------------|-----------------------------------------------------------|
| ``mobileBreakpoint``        | Breakpoint for mobile view in pixels                      |
| ``fontFamily``              | Font family used throughout the form                      |
| ``fontSizeMd``              | Font size used for regular text on the form               |
| ``fontSizeLg``              | Font size used for large text on the form                 |
| ``fontWeightRegular``       | Font weight for regular text                              |
| ``fontWeightBold``          | Font weight for bold text                                 |
| ``colorText``               | Primary text color used throughout the form               |
| ``colorTextError``          | Text color used for error messages                        |
| ``colorPlaceholder``        | Input placeholder color                                   |
| ``colorBorder``             | Border color of the form input                            |
| ``colorBorderError``        | Border color of the form input when there is an error     |
| ``colorBorderHover``        | Border color of the form input when hovered               |
| ``colorBackgroundError``    | Background color of the form input when there is an error |
| ``colorBackgroundDisabled`` | Background color of the form input when disabled          |

- ``initialValues`` (optional)

Provide initial customer information that will be displayed in the tokenization form. The form will render with empty fields if not provided.

- ``showInitialValuesToggle`` (optional)

Show checkbox to toggle between initial values and empty fields. Default is ``false``.

- ``initialValuesToggleLabel`` (optional)

Label for the initial values toggle checkbox. Default is ``Same as guest``.

- ``sections`` (optional)

Change the order of the form sections. Default is ``["cardholderName", "paymentDetails", "billingAddress"]``.

- ``showSupportedCards`` (optional)

Display section with a list of supported card brands at the top of the form. Default is ``true``.

- ``showPciCompliantLink`` (optional)

Display a PCI compliance note at the bottom of the form. Default is ``true``.

## ``guestyTokenization.validate()``

Triggers validation of the form fields and displays error messages if any.

Returns void.

## ``guestyTokenization.submit()``

Triggers validation of the form fields and displays error messages if any.
If there are no errors, submits the form and returns a Promise that resolves with the token or rejects with an error.


## ``guestyTokenization.destroy()``

Destroys the iframe and removes it from the DOM. Removes all event listeners 
