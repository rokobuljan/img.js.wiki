# Welcome to img.js
Boost your JavaScript dev-snippets arsenal with ***img.js*** - the **placeholder images generator**!

### Small

**1KB** JavaScript file

### Offline friendly

**img.js** mimicks the way **online placeholder services** (like [placehold.it](http://placehold.it/)) generate images by reading custom URI parameters to sculpt the desired width, height, colors or even custom image text.

### How it works

Instead of requesting external websites for images,  
img.js will search your document for HTML `img` elements by either **src** `src="img.js/...` or **data** `data-imgsrc` attributes,  
**HTML5** `canvas` will than serve your to elements (by inserting into the `src` attribute) the generated **`base64` encoded image string**!

♥
