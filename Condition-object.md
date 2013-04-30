"Condition object" is used in the "[$.depend](https://github.com/garafu/jquery.depend/wiki/$.depend)" method.  
This object has following properties.

 * **Properties**
   * on
   * exe

## .on
**type :** `boolean`  
Execution condition.
This property is set like: `$.browser.is("msie")`.
If this property does not exists, the condition is considered default.

## .exe
**type :** `function`  
Process to be executed when the conditions have been met.