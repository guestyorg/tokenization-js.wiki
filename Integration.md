### Manually include a script tag

Add a script tag to your application ``head`` or ``body``.
This loads ``guestyTokenization`` object to the global ``window`` scope of the browser

```html
<script src="https://pay.guesty.com/tokenization/v1/init.js"></script>
```

#### Note: To be PCI-compliant, you must load the SDK directly from https://pay.guesty.com. You cannot include it in a bundle or host it yourself

### Use it as an ES module

See [tokenization-js](https://github.com/guestyorg/tokenization-js) 

```sh
npm install @guesty/tokenization-js
```

```js
import { loadScript } from "@guesty/tokenization-js";

try {
    const guestyTokenization = await loadScript();
    // Guesty Tokenization JS SDK is loaded and ready to use
} catch (error) {
    console.error("Failed to load the Guesty Tokenization JS SDK script", error);
}
```

Add container element to your page for the iframe to be rendered in

```html
<div id="guesty-tokenization-container"></div>
```

Call ``guestyTokenization.render(options)`` function to render the iframe in the container element

See [Reference](https://github.com/guestyorg/tokenization-js/wiki/Reference) for all customization options

```js
try {
    // start loading iframe
    await guestyTokenization.render({
        containerId: "guesty-tokenization-container",
        providerId: "YOUR_PAYMENT_PROVIDER_ID"
    });
    // iframe loading finished
} catch (e) {
    console.error("Failed to render the Guesty Tokenization form", e);  
}

```

Call guestyTokenization.submit() function to submit the form

```js
try {
    const token = guestyTokenization.submit();
    // Process token via Guesty's API
} catch (e) {
    console.error("Failed to submit the Guesty Tokenization form", e);
}
```



