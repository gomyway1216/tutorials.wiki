## Flexbox
https://css-tricks.com/snippets/css/a-guide-to-flexbox/

## Using multiple CSS classes
https://stackoverflow.com/questions/33949469/using-css-modules-how-do-i-define-more-than-one-style-name/33949534

## Centering the elements
### When using flex-direction to row, use
```css
justify-content: center;
```
### When using flex-direction to column, use
```css
align-items: center;
```

### applying css classname conditionary
```javascript
className={
  styles.item && props.drinkCounter < 3 ? styles.drinkCountNormal : styles.drinkCountExceed
}
```

## css Positioning
<br />
<br />
It is static by default 
When 

```css
position: relative
```
Top: 10px push down the element by 10 px. It covers the other elem including parent
<br />

```css
Position: absolute
```
Set the position absolutely and removes from the document flow. So, it is not part of its parent any more
So, if we want to make the position absolute top of the parent element, we also have to set the position of parent relative also. So, it would be like

```css
.parent {
  position: relative; // absolute also works
}

.child-one {
  position: absolute;
  top: 0;
}
```
<img width="564" alt="Screen Shot 2020-03-31 at 9 27 18 AM" src="https://user-images.githubusercontent.com/32227575/78038050-f5a45200-7331-11ea-9bda-f4c2b9e86949.png">

If we don't set the position: relative, it is going to check it's parent if there isn't goes to next parents...
it goes all the way to HTML root.

### fixed

```css
.parent {
  position: relative;
  height: 200vh;
}

.child-one {
  position: fixed;
  top: 0;
}
```

<img width="394" alt="Screen Shot 2020-03-31 at 9 36 37 AM" src="https://user-images.githubusercontent.com/32227575/78038991-220c9e00-7333-11ea-9b48-60bfcde6542e.png">

fixed stick to the top even scrolling 

<img width="279" alt="Screen Shot 2020-03-31 at 9 46 22 AM" src="https://user-images.githubusercontent.com/32227575/78040039-7fedb580-7334-11ea-9fdf-7311ef99670c.png">

## sticky
sticky is the combo of absolute and fixed

<img width="419" alt="Screen Shot 2020-03-31 at 9 50 05 AM" src="https://user-images.githubusercontent.com/32227575/78040413-02767500-7335-11ea-9ed2-8e27405486ce.png">

But when we scroll,

<img width="341" alt="Screen Shot 2020-03-31 at 9 52 25 AM" src="https://user-images.githubusercontent.com/32227575/78040649-5719f000-7335-11ea-8d7e-10737a126e24.png">

It becomes the fixed position.

### reference
https://www.youtube.com/watch?v=jx5jmI0UlXU

## Padding vs Margin
padding is the spacing inside the border and margin is the spacing outside the border.

## build triangle with CSS
in HTML,
```html
<div class="tri>
</div>
```

in CSS,
```css
.tri {
  height: 0;
  width: 0;
  border-top: 100px solid transparent;
  border-bottom: 100px solid transparent;
  border-right: 100px solid yellow;
}
```

<img width="352" alt="Screen Shot 2020-04-01 at 11 12 19 AM" src="https://user-images.githubusercontent.com/32227575/78160501-aaf60900-7409-11ea-8fe4-1b9d76ced7f0.png">


## Margin definition from Codementor
Horizontal margins (left and right), like padding, are always displayed and added together. For example, if two divs with ids #div-one and #div-two, are next to each other, they will be as far apart as the sum of their adjacent margins.

```css
#img-one {
  margin-right: 20px;
}

#img-two {
  margin-left: 20px;
}
```

In this example, the space between the #img-one and #img-two borders is 40 pixels. The right margin of #img-one (20px) and the left margin of #img-two (20px) add to make a total margin of 40 pixels.

Unlike horizontal margins, vertical margins do not add. Instead, the larger of the two vertical margins sets the distance between adjacent elements.

```css
#img-one {
  margin-bottom: 30px;
}

#img-two {
  margin-top: 20px;
}
```