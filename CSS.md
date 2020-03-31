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


