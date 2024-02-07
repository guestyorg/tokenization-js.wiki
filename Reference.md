## ``guestyTokenization.render(options)``

Renders the Guesty tokenization form in the provided container element.
The form is rendered in an iframe to ensure PCI compliance.

Returns a Promise that resolves after the iframe is loaded or is rejected if the iframe fails to load.

### Options

**``containerId`` (required)**

The ID of the container element within which the iframe will be rendered.

**``providerId`` (required)**

The ID of the payment provider for which the form is rendered.

**``amount`` (required)**

Amount of the future payment.

**``currency`` (required)**

Currency code of the future payment (e.g. "USD", "GBP"...).

**``onStatusChange`` (optional)**

A callback function to be called when the validity of the form changes. Boolean value will be passed as an argument

```js
const onStatusChange = (isValid) => {
  // process value
}
```

**``styles`` (optional)**

An object containing style variables to apply to the form.

| Variable                    | Description                                               |
|-----------------------------|-----------------------------------------------------------|
| ``mobileBreakpoint``        | Breakpoint for mobile view in pixels                      |
| ``fontFamily``              | Font family used throughout the form                      |
| ``fontSizeMd``              | Font size used for regular text on the form               |
| ``fontSizeLg``              | Font size used for large text on the form                 |
| ``fontWeightRegular``       | Font weight for regular text                              |
| ``fontWeightBold``          | Font weight for bold text                                 |
| ``borderRadius``            | Border radius of the form input                           |
| ``inputHeight``             | Height of the form input                                  |
| ``inputPadding``            | Padding of the form input                                 |
| ``colorText``               | Primary text color used throughout the form               |
| ``colorTextError``          | Text color used for error messages                        |
| ``colorPlaceholder``        | Input placeholder color                                   |
| ``colorBorder``             | Border color of the form input                            |
| ``colorBorderError``        | Border color of the form input when there is an error     |
| ``colorBorderHover``        | Border color of the form input when hovered               |
| ``colorFormBackground``     | Background color of the form                              |
| ``colorBackgroundError``    | Background color of the form input when there is an error |
| ``colorBackgroundDisabled`` | Background color of the form input when disabled          |

**``initialValues`` (optional)**

Provide initial customer information that will be displayed in the tokenization form. The form will render with empty fields if not provided.

**``showInitialValuesToggle`` (optional)**

Show checkbox to toggle between initial values and empty fields. The default is ``false``.

**``initialValuesToggleLabel`` (optional)**

Label for the initial values toggle checkbox. The default is ``Same as guest``.

**``sections`` (optional)**

Change the order of the form sections. The default is ``["cardholderName", "paymentDetails", "billingAddress"]``.

**``showSupportedCards`` (optional)**

Display section with a list of supported card brands at the top of the form. The default is ``true``.

**``showPciCompliantLink`` (optional)**

Display a PCI compliance note at the bottom of the form. The default is ``true``.

## ``guestyTokenization.validate()``

Triggers the validation of the form fields and displays error messages if any. 
Returns void.

## ``guestyTokenization.submit()``

Triggers the validation of the form fields and displays error messages if any.
If there are no errors, submits the form and returns a Promise that resolves with the payment method or rejects with an error.


## ``guestyTokenization.destroy()``

Destroys the iframe and removes it from the DOM. Removes all event listeners.
