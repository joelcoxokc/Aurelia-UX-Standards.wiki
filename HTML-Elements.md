

> CustomElements for usage in HTML


## WKButtonElement

```html

<wk-button btn="primary"> Button </wk-button>

<!-- Button Size -->
<wk-button size="full"> Button </wk-button>

<!-- Button Anchor -->
<wk-button href="#/home"> Button </wk-button>

<!-- Button Icon -->
<wk-button icon="bell"> Button </wk-button>
<wk-button icon="arrow-thin-right"> Button </wk-button>


<!-- Disabled -->
<wk-button btn="primary" disabled> Disabled Button </wk-button>

```

## ButtonGroupElement

```html

<!-- Justify:Default-->
<button-group justify>
  <wk-button btn="primary"> Button One</wk-button>
  <wk-button btn="primary"> Button Two</wk-button>
  <wk-button btn="primary"> Button Three</wk-button>
</button-group>

<!-- Center -->
<button-group center>

<!-- align-right -->
<button-group halign-right>

<!-- align-left -->
<button-group halign-left>
```

## ButtonBarElement

```html

<button-bar>
  <wk-button btn="primary" size="full"> Button </wk-button>
</button-bar>

<button-bar>
  <button-group align-left>
    <wk-button btn="primary"> Button One</wk-button>
    <wk-button btn="primary"> Button Two</wk-button>
    <wk-button btn="primary"> Button Three</wk-button>
  </button-group>
</button-bar>
```



## TextInputElement

```html

<text-input>
  <label>Label</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</text-input>

<!-- Resizable -->
<text-input resizable></text-input>

<!-- Disabled -->
<text-input disabled></text-input>

<!-- Required -->
<text-input required></text-input>

<!-- Typeahead -->
<text-input>
  <label>Search</label>
  <input-details>
    <option></option>
  </input-details>
  <!-- or -->
  <input-details data.bind="inputData"></input-details>
</text-input>

```


## RadioInputElement

```html
<radio-input>
  <label>Some Radio</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</radio-input>

```

## CheckboxInputElement

```html
<checkbox-input>
  <label>Some Radio</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</checkbox-input>

```


## SwitchInputElement

```html
<switch-input>
  <label>Some Radio</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</switch-input>
```




## HTMLForm

```html
<wk-form>

  <form-group>
    <text-input></text-input>
    <text-input></text-input>
    <text-input></text-input>
    <checkbox-input></checkbox-input>
    <switch-input></switch-input>
  </form-group>

  <form-group>
    <div></div>
    <text-input></text-input>
  </form-group>

  <ADA-messages>
    <!-- If element Exists ADA messages will appear here instead of the input Element-->
  </ADA-messages>
  <form-errors>
    <!-- If element Exists Form messages will appear here instead of the input Element -->
  </form-errors>
</wk-form>
```

##Validation

```javascript

export class MyPage {

  validate(ensure) {
    ensure('username')
      .exists()
      .isString()

    ensure('zipcode')
      .exists()
      .isZipcode();

    ensure('password')
      .exists()
      .isString()
      .isMax(20)
      .isMin(6);
  }
}

```


```html
<template>
  <wk-form>
    <text-input name="username">
      <label>Username</label>
    </text-input>
    <text-input name="zipcode">
      <label>ZipCode</label>
    </text-input>
    <text-input name="password">
      <label>Password</label>
    </text-input>
  </wk-form>
</template>

```


