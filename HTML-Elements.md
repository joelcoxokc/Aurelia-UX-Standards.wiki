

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

<control-text>
  <label>Label</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</control-text>

<!-- Resizable -->
<control-text resizable></control-text>

<!-- Disabled -->
<control-text disabled></control-text>

<!-- Required -->
<control-text required></control-text>

<!-- Typeahead -->
<control-text>
  <label>Search</label>
  <input-details>
    <option></option>
  </input-details>
  <!-- or -->
  <input-details data.bind="inputData"></input-details>
</control-text>

```


## RadioInputElement

```html
<control-radio>
  <label>Some Radio</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</control-radio>

```

## CheckboxInputElement

```html
<control-checkbox>
  <label>Some Radio</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</control-checkbox>

```


## SwitchInputElement

```html
<control-switch>
  <label>Some Radio</label>
  <help>Help Message</help>
  <ADA-message>Input your fist Name</ADA-message>
  <error name="noValue"> Value Required</error>
  <error name="wrongValue"> Invalid value</error>
</control-switch>
```




## HTMLForm

```html
<wk-form>

  <form-group>
    <control-text></control-text>
    <control-text></control-text>
    <control-text></control-text>
    <control-checkbox></control-checkbox>
    <control-switch></switch-input>
  </form-group>

  <form-group>
    <div></div>
    <control-text></control-text>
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
    <control-text name="username">
      <label>Username</label>
    </control-text>
    <control-text name="zipcode">
      <label>ZipCode</label>
    </control-text>
    <control-text name="password">
      <label>Password</label>
    </control-text>
  </wk-form>
</template>

```


