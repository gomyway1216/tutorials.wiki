## Error
* Typo. Check variable name is correctly inherited.


## Tips
* Use proptype library from react to know what to be passed
* Comment a lot by TSX style.
* Use useContext to prevent passing down props too many times.
* Use utility function to bring some logic outside
* * This would be useful to shorten the file
* * The utility function might be used by some other place. Avoid repeating same type of code
* * * Example: useFech in venture-cafe-bar 
* * * * https://github.com/gomyway1216/venture-cafe-tokyo-bar/blob/dev/src/hooks/useApi.js