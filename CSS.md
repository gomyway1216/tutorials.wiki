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

CSS
It is static by default 
When position: relative
Top: 10px push down the element by 10 px. It covers the other elem including parent

Position: relative
Set the position absolutely and removes from the flow. So, it is not part of its parent any more
So, if we want to make the position absolute top of the parent element, we also have to set the position of parent relative also. So, it would be like
```css
.parent {
  position: relative;
}

.child-one {
  position: absolute;
  top: 0;
}
```


