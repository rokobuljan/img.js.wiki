# Welcome to img.js
Boost your JavaScript dev-snippets arsenal with ***img.js*** - the **placeholder images generator**!

### Small

**1KB** JavaScript

### Offline friendly

**img.js** mimicks the way **online placeholder services** (like [placehold.it](http://placehold.it/)) generate images by reading custom URI parameters to sculpt the placeholder width, height, colors and a custom image text.

### How it works

Instead of requesting external websites for images,  
img.js will search your document for HTML `img` elements by either **src** `src="img.js/...` or **data** `data-imgsrc` attributes
 
**HTML5** `canvas` creates the placeholder image and it's **base64** encoded string representation is than sent to the image `src` attribute.

♥
