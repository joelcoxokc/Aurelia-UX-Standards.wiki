


#WK Flex Layout

##Markup Example

![Example Image](https://github.com/joelcoxokc/Aurelia-UX-Standards/blob/master/flexbox-example.png)

##Column Masonry Example

![Column Masonry Example](https://github.com/joelcoxokc/Aurelia-UX-Standards/blob/master/column-masonry.png)

## Warning

All property values must not have a space after the semi-colon;

**EXAMPLE**

```html
<!-- AVOID -->
<div attribute="property: value">

<!-- RECOMMENDED -->
<div attribute="property:value">
```


##Bourbon.io

> We are using the Bourbon sass mixins library.

Further documentation can be found at [**bourbon.io**](http://boubon.io)


## Dev

include the sass-task file in your gulp-tasks

```
npm install --save-dev gulp-sass node-neat gulp-plumber gulp-sourcemaps gulp-autoprefixer gulp-concat gulp-minify-css sassdash
```

Make sure the source paths match up properly

## flexbox

> the flexbox instructs the element to either be a column or a row


By default the flexbox will be a `row`

### flexbox `row`

>The **row** creates a flexbox with a row flex-direction


**@usage:**
 - `row`
 - `row-xs`
 - `row-sm`
 - `row-md`
 - `row-lg`
 - `row-xl`

**NOTE:** if using the `row` property, it will override any media-query. Therefor the element will be a row across all screen sizes.

```html

<section flexbox="row"></section>

```

### flexbox `column`

>The **column** creates a flexbox with a column flex-direction

**@usage:**
 - `column`
 - `column-xs`
 - `column-sm`
 - `column-md`
 - `column-lg`
 - `column-xl`

**NOTE:** if using the `column` property, it will override any media-query. Therefor the element will be a column across all screen sizes.

```html

<section flexbox="column"></section>
<section flexbox="row-xs column-md"></section>

```


## flex

> The **flex** attribute specifies the flex-basis of the element

The flex attribute will obviously only work inside of a flex container, whether an `flexbox=""` or a custom flex-box container.

**NOTE:** The flex attribute can be used one of two ways.
 - 1: with media-queries
 - 2: without media-queries
 - 3: default usage

**The Cannot be used together**

By default the `flex` will take up all available space.

**@default usage**

In this example, the div will have evenly distributed widths

```html

<section flexbox="row">

    <div flex></div>
    <div flex></div>
    <div flex></div>

</section>

```

**@SCSS**

```scss

[flex] {
    @include flex(1 0 auto);
}

```

**@usage without media-queries**
 - `flex="#{1-100}"`

The following three examples will all behave the same.

In this example, the first two divs will take up the first half of the screen, while the third div will take up the remaining half.

```html

<section flexbox="row">

    <div flex="25"></div>
    <div flex="25"></div>
    <div flex="50"></div>

</section>

<!-- or -->

<section flexbox="row">

    <div flex></div>
    <div flex></div>
    <div flex="50"></div>

</section>

<!-- or -->

<section flexbox="row">

    <div flex="25"></div>
    <div flex="25"></div>
    <div flex></div>

</section>

```

**@SCSS**

**NOTE:** sizes **33** and **66** will be compensated for.

```scss

[flex="25"] {
    @include flex(0 0 25%);
}


[flex="33"] {
    @include flex(0 0 33.3333%);
}

[flex="66"] {
    @include flex(0 0 66.6666%);
}

```


**@usage with media-queries**
 - `flex="#{xs-lg}-#{1-100}"`


**On an extra small screen**
Each div will take up half of the screen. The last div will exceed the screen's width, so it will wrap under the first two divs

**On a Medium Screen**
In this example, the first two divs will take up the first half of the screen, while the third div will take up the remaining half.

```html

<section flexbox="row">

    <div flex="xs-50 md-25"></div>
    <div flex="xs-50 md-25"></div>
    <div flex="50"></div>

</section>


```

**@SCSS**

**NOTE:** sizes **33** and **66** will be compensated for.

**@media-queries**
 - **${basis}-xs** | phone:   Extra small hand-held device
 - **${basis}-sm** | phone:   small hand-help device
 - **${basis}-md** | Tablet:  Medium hand-held device
 - **${basis}-lg** | Desktop: Large device
 - **${basis}-xl** | Deskotp: Extra large device

```scss

@include breakpoint(xs){
    [flex~="#{$basis}-xs"] {
        @include flex(0 0 $basis);
    }
}

@include breakpoint(sm){
    [flex~="#{$basis}-sm"] {
        @include flex(0 0 $basis);
    }
}

@include breakpoint(md){
    [flex~="#{$basis}-md"] {
        @include flex(0 0 $basis);
    }
}

@include breakpoint(lg){
    [flex~="#{$basis}-lg"] {
        @include flex(0 0 $basis);
    }
}

@include breakpoint(xl){
    [flex~="#{$basis}-xl"] {
        @include flex(0 0 $basis);
    }
}

```


#flexbox



> The flex options goes on the flex Element


**NOTE:** Either or will work if you have the following

```html
<div flex="50" flexbox="row"></div>
```

> The **valign:** property specifies the align-items css property

**@usage**
 - **halign:left** Will align the columns to the start
 - **halign:center** Will align the columns to the center
 - **halign:right** Will align the columns to the end
 - **halign:baseline** Will align the columns to the baseline

```html

<section flexbox="row halign:left;"></section>
<section flexbox="row halign:center;"></section>
<section flexbox="row halign:right;"></section>
<section flexbox="row halign:baseline;"></section>


<div flex="50" flexbox="halign:left;"></div>
<div flex="50" flexbox="halign:center;"></div>
<div flex="50" flexbox="halign:right;"></div>
<div flex="50" flexbox="halign:baseline;"></div>

```

**@SCSS**

```scss

/*     halign:left     */

[flexbox~="halign:left"],
[flexbox~="halign:left"] {
    @include align-items(flex-start);
}

/*     halign:center     */

[flexbox~="halign:center"],
[flexbox~="halign:center"] {
    @include align-items(center);
}

/*     halign:right     */
[flexbox~="halign:right"],
[flexbox~="halign:right"] {
    @include align-items(flex-end);
}

/*     halign:baseline     */
[flexbox~="halign:baseline"],
[flexbox~="halign:baseline"] {
    @include align-items(baseline);
}

```


### *-options `valign:#{$justification}`

> The **align:** property specifies the horizontal alignment of the inner columns

**@usage**
 - **valign:top** Will justify the content to the start
 - **valign:middle** Will justify the content to the center
 - **valign:bottom** Will justify the content to the end
 - **valign:around** Will justify the content with space around
 - **valign:between** Will justify the content with space between

```html

<section flexbox="row valign:top;"></section>
<section flexbox="row valign:middle;"></section>
<section flexbox="row valign:bottom;"></section>
<section flexbox="row valign:around;"></section>
<section flexbox="row valign:between;"></section>


<div flex="50" flexbox="valign:top;"></div>
<div flex="50" flexbox="valign:middle;"></div>
<div flex="50" flexbox="valign:bottom;"></div>
<div flex="50" flexbox="valign:around;"></div>
<div flex="50" flexbox="valign:between;"></div>

```

**@SCSS**

```scss

/*     valign:top     */

[flexbox~="valign:top"],
[flexbox~="valign:top"] {
    @include align-items(flex-start);
}

/*     valign:middle     */

[flexbox~="valign:middle"],
[flexbox~="valign:middle"] {
    @include align-items(center);
}

/*     valign:bottom     */
[flexbox~="valign:bottom"],
[flexbox~="valign:bottom"] {
    @include align-items(flex-end);
}

/*     valign:around     */
[flexbox~="valign:around"],
[flexbox~="valign:around"] {
    @include align-items(space-around);
}

/*     valign:between     */
[flexbox~="valign:between"],
[flexbox~="valign:between"] {
    @include align-items(space-between);
}

```


### *-options `content:#{$alignment}`

> The **content:** property specifies the align-content css property

**@usage**
 - **content:start** Will align the content to the start
 - **contenhalign:center** Will align the content to the center
 - **content:end** Will align the content to the end
 - **content:baseline** Will align the content to the baseline

```html

<section flexbox="row content:start;"></section>
<section flexbox="row contenhalign:center;"></section>
<section flexbox="row content:end;"></section>
<section flexbox="row content:baseline;"></section>


<div flex="50" flexbox="content:start;"></div>
<div flex="50" flexbox="contenhalign:center;"></div>
<div flex="50" flexbox="content:end;"></div>
<div flex="50" flexbox="content:baseline;"></div>

```

**@SCSS**

```scss

/*     content:start     */

[flexbox~="content:start"],
[flexbox~="content:start"] {
    @include align-content(flex-start);
}

/*     contenhalign:center     */

[flexbox~="contenhalign:center"],
[flexbox~="contenhalign:center"] {
    @include align-content(center);
}

/*     content:end     */
[flexbox~="content:end"],
[flexbox~="content:end"] {
    @include align-content(flex-end);
}

/*     content:baseline     */
[flexbox~="content:baseline"],
[flexbox~="content:baseline"] {
    @include align-content(baseline);
}

```


### *-options `self:#{$alignment}`

> The **self:** property will override the parent's **align:** property allowing the individual element to be aligned differently.

**@usage**
 - **self:start** Will align the element to the start
 - **self:center** Will align the element to the center
 - **self:end** Will align the element to the end
 - **self:baseline** Will align the element to the baseline

```html

<section flexbox="row self:start;"></section>
<section flexbox="row self:center;"></section>
<section flexbox="row self:end;"></section>
<section flexbox="row self:baseline;"></section>


<div flex="50" flexbox="self:start;"></div>
<div flex="50" flexbox="self:center;"></div>
<div flex="50" flexbox="self:end;"></div>
<div flex="50" flexbox="self:baseline;"></div>

```

**@SCSS**

```scss

/*     self:start     */

[flexbox~="self:start"],
[flexbox~="self:start"] {
    @include align-self(flex-start);
}

/*     self:center     */

[flexbox~="self:center"],
[flexbox~="self:center"] {
    @include align-self(center);
}

/*     self:end     */
[flexbox~="self:end"],
[flexbox~="self:end"] {
    @include align-self(flex-end);
}

/*     self:baseline     */
[flexbox~="self:baseline"],
[flexbox~="self:baseline"] {
    @include align-self(baseline);
}

```



### *-options `order:#{$order}`

> The **order:** property specifies the order of the row.

**@usage**
 - **order:first** Will place any given row as the first row
 - **order:last** Will place any given row as the last row

```html

<section flexbox="row"></section>
<section flexbox="row order:last;"></section>
<section flexbox="row order:first;"></section>

<!-- Will visually appear as -->

<section flexbox="row order:first;"></section>
<section flexbox="row"></section>
<section flexbox="row order:last;"></section>
```


```html

<div flex="50"></div>
<div flex="50" flexbox="order:last;"></div>
<div flex="50" flexbox="order:first;"></div>

<!-- Will visually appear as -->

<div flex="50" flexbox="order:first;"></div>
<div flex="50"></div>
<div flex="50" flexbox="order:last;"></div>
```

**@SCSS**

```scss

/*     order:first     */

[flexbox~="order:first"],
[flexbox~="order:first"] {
    @include order(-1);
}

/*     order:last     */

[flexbox~="order:last"],
[flexbox~="order:last"] {
    @include order(1);
}

```
