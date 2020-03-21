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