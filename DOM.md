#DOM

> replacement for the document API


**AVOID USING window.document**

##DOM API

> The following Methods are the same as `document.${methodName}`;


```Javascript


DOM.Element                   == document.Element;
DOM.SVGElement                == document.SVGElement;
DOM.boundary                  == document.boundary;
DOM.addEventListener          == document.addEventListener;
DOM.removeEventListener       == document.removeEventListener;
DOM.adoptNode                 == document.adoptNode;
DOM.createTextNode            == document.createTextNode;
DOM.createComment             == document.createComment;
DOM.createDocumentFragment    == document.createDocumentFragment;
DOM.createMutationObserver    == document.createMutationObserver;
DOM.createCustomEvent         == document.createCustomEvent;
DOM.dispatchEvent             == document.dispatchEvent;
DOM.getComputedStyle          == document.getComputedStyle;
DOM.getElementById            == document.getElementById;
DOM.querySelectorAll          == document.querySelectorAll;
DOM.nextElementSibling        == document.nextElementSibling;
DOM.createTemplateFromMarkup  == document.createTemplateFromMarkup;
DOM.appendNode                == document.appendNode;
DOM.replaceNode               == document.replaceNode;
DOM.removeNode                == document.removeNode;
DOM.injectStyles              == document.injectStyles;

```


##USAGE


```javascript

import {inject} from 'aurelia-dependency-injection';
import {DOM} from 'aurelia-pal';

@inject(DOM.Element, DOM.Events)
export class MyElement {

  constructor(element, events) {
    this.element = element;
    this.events  = events;
  }

  bind() {
    let node = DOM.createElement('button', {
      classList: ['btn', 'btn-primary'],
      text: 'Submit',
      type: 'submit',
      css: {
        textTransform: 'uppercase'
      }
    })
    this.element.appendChild(node);

    this.events.subscribe('click', (event)=> {
      event.dispose();
    });
  }

  unbind() {
    this.events.disposeAll();
  }
}

```


##Handling Events

> Do NOT use `Element.on${eventName} or window.on${eventName}`;

> CustomElements and CustomAttributes

```javascript

import {inject} from 'aurelia-dependency-injection';
import {DOM} from 'aurelia-pal';

@inject(DOM.Element, DOM.Events)
export class MyElement {

  constructor(element, events) {
    this.element = element;
    this.events  = events;
  }

  bind() {
    this.events.subscribe('tap', (event)=> {
      event.dispose();
    });
  }

  unbind() {
    // This is Not Necessary because Aurelia's binding engine will now dispose all for you.
    // This is simply a reference to what is happening in the background
    this.events.disposeAll();
  }
}

```


> Static Elements Events

```javascript

import {inject} from 'aurelia-dependency-injection';
import {DOM} from 'aurelia-pal';

@inject(DOM.Element)
export class MyElement {

  constructor(element) {
    this.element = element;
  }

  bind() {
    this.button = DOM.select(this.element, 'button');
    this.button.events.subscribe('tap', (event)=> {
      event.dispose();
    });
  }

  unbind() {
    // This is required because Events is not being injected, so Aurelia's DI is not aware of existing Event reference
    this.button.events.disposeAll();
  }
}

```



> Modified Methods Existing on DOM


### DOM.createElememt(tagName: String, elementInstruction: ElementInstruction):HTMLElement

> **NOTE** All key values not specified in elementInstruction will be considered as attributes

```javascript
interface ElementInstruction {
  className: String,            // ClassName string. This will be applied before classList so classList will not be replaced
  classList: Array<string>,     // Array of class Names
  html: String,                 // element.innerHTML
  text: String,                 // element.innerText
  animate: Boolean,             // applies the class au-animate
  children: Array<HTMLElement>, // Array of child elements to be appended
  dataset: Object,              // Dataset to add to the Element
  css: Object,                  // CSSDeclaration
  attributes: Object            // Key=>Value pair of attributes.
                                // All key values not specified in elementInstruction will be considered attributes
}
```

**Usage**

```javascript

  let children = [];

  children.push(DOM.createElement('span', {className: 'icon-check'}));
  children.push(DOM.createElement('span', {className: 'icon-star'}));

  let node = DOM.createElement('button', {
    classList: ['btn', 'btn-primary'],
    text: 'Submit',
    type: 'submit',
    animate: true,
    children: children,
    css: {
      textTransform: 'uppercase'
    }
  })

```
**will produce the following**

```html

<button type="submit" class="btn btn-primary au-animate" style="text-transform:uppercase;">
  <span class="icon-check"></span>
  <span class="icon-star"></span>
  Submit
</button>
```
