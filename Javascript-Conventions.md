#Javascript Conventions
###Important!
 * Do not use ES6 yet. (Simply cause not everybody here is that proficient at Javascript)

## DRY Principle
[Don't Repeat Yourself](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself)

## Manifesto
1. Use [soft tabs](http://stackoverflow.com/questions/9446109/soft-tabs-or-hard-tabs) with 4 spaces.
2. Beautiful Syntax

    A. Parentheses, Spacing, Braces, Linebreaks

    ```javascript
    /*
        if/else/for/while/try always have braces and span multiple lines
    */

    // Bad
    if (condition)
        dothis();

    // Good
    if (condition) {
        dothis();
    }
    ```

    ```javascript
    /*
        Insert spaces between reserved words and (), {} and operators
    */

    // Bad
    for(i=0;i<len;i+=1){

    }

    // Good
    for (i = 0; i < len; i += 1) {

    }
    ```

    ```javascript
    /*
        If the code block contains a lot of statements, apply proper linebreaks
    */

    // Bad
    if (condition) {
        myVar = myObject.doSomething(inThis, andThis);
        mySecondVar = yourObject.thing.doThings(myVar);
        if (anotherCondition) {
            thirdVar = something();
        }
    }

    // Good
    if (condition) {

        myVar = myObject.doSomething(inThis, andThis);
        mySecondVar = yourObject.thing.doThings(myVar);
        if (anotherCondition) {
            thirdVar = something();
        }
    }

    ```

    B. Assignments, Declarations, Functions ( Named, Expression, Constructor )
    * Avoid single character variable names except for variable loops (i, j).
    * Variable names should be short and concise.
    * Variables should start with small caps, except for constants and collections.
    * Constants must be ALL CAPS.
    ```javascript
    /*
        Use only one `var` per function
        Variable declaration should always the first statement
        It's like listing ingredients before you cook

    */
    // Bad
    function foo () {
        // some statements
        var a = 3;
    }

    // Good
    function foo () {
        var a = 3;

        // some statements
    }
    ```

    ```javascript
    /*
        Declare initialized variables first
        Followed by uninitialized variables
        Followed by functions
        Sorting lines by character length can also add more readability
        If there are a lot of variables, group them by linebreaks
    */

    // Bad

    function foo () {

    }

    var myThing,
        myThirdThing,
        mySecondThing,
        thing = '';

    // Good
    var thing = '',

        mySecondThing,
        myThirdThing,
        myThing;

    function foo () {

    }
    ```

    ```javascript
    /*
        Always name functions
        it helps on profiling and debugging
    */

    // not really Bad
    var foo = function () {

    }

    // Good
    function foo () {

    };
    ```

    C. Magic numbers

    Never have [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)).

    ```javascript
    // good
    var numberOfMonkeys = 12;

    for (var i = 0; i < numberOfMonkeys; i++) {
        monkeys[i].feed();
    }

    // bad
    for (var i = 0; i < 12; i++) { // what is 12??
        monkeys[i].feed();
    }
    ```

    D. Consistency Always Win

    ```javascript
    /*
        Notice the spaces in the following snippets
    */

    if (condition) {
        // statements
    }

    while (condition) {
        // statements
    }

    for (declaration; condition; increment/decrement) {
        // statements
    }

    if (condition) {
        // statements
    }
    else {
        // statements
    }

    switch (foo) {
        case 1 :
            // statements
            break;

        case 2 :
            // statements
            break;

        case 3 :
            // statements
            break;

        default :
            // statements
    }

    var foo = [1, 2, 3],
        bar = {
            prop1: value,
            prop2: value2
        };

    if (foo === bar) {

    }

    var foo = 1 + (1 * 2);
    ```

    E. Quotes

    ```javascript
    /*
        Single quotes on strings
    */
    var foo = 'string';
    ```

    F. End of Lines and End of File

    ```javascript
    // Always trim trailing spaces

    var a = 1;

    // There should not be anymore character after the semi-colon
    // Put an empty line before end of file
    ```

    G. Forming and accessing objects and arrays

    ```javascript
    /*
        When forming an object, do put quotes on the property unless needed.
        YOU HAVE TO USE QUOTES ON TEMPLATE EVENT HELPERS!
    */

    // Bad
    var obj = {
        'prop1': 'value',
        'prop2': 'value2'
    };

    // Good
    var obj = {
        prop1: 'value',
        prop2: 'value2',
        'special-property': 'value3'
    };
    ```

    ```javascript
    /*
        Always always always access properties using dot notation unless not allowed
    */

    // Bad
    obj['prop'] = 'new_value';

    // Good
    obj.prop = 'new value';
    obj['special-property'] = 'new value';
    ```

    ```javascript
    /*
        When forming an array, just try to have a good alignment
    */

    // Bad
    var obj = ['something', 'somethingAgain'];

    // Good
    var obj = [
        'something',
        'somethingAgain'
    ];
    ```

    ```javascript

    /*
        Make the object/array a one-liner if there's only 1 property/element
        and the value is not that long
    */

    // Bad
    var obj = {
        prop1 : 'value1'
    };

    var array = [
        'something'
    ];

    // Good
    var obj = {prop1: 'value1'};

    var array = ['something'];
    ```

    H. Ternary operators

    ```javascript

    // on a normal condition

    temp = condition
        ? value
        : value2;


    // on variable declaration:

    var temp = condition
            ? value
            : value2,
        temp2 = null,
        moreVariables..
    
    
    // Note that if the condition and values are short, one-liner is fine. Example:
    
    var temp = hidden ? 10 : 5,
    ```

3. Type Checking

    A. Actual Types

    ```javascript
    // String :
    typeof variable === 'string'

    // Number :
    typeof variable === 'number'

    // Boolean :
    typeof variable === 'boolean'

    // Object :
    typeof variable === 'object'

    // Array :
    Array.isArray(variable)

    // null :
    variable === null

    // undefined :
    typeof variable === 'undefined'

    // null or undefined or 0 or '':
    !variable

    // property exists :
    object.hasOwnProperty(property)
    ```

    B. Typecasting / Coerced Types

    ```javascript
    // string to number
    +'1'; // 1
    // or
    parseInt('1'); // 1

    // to boolean
    !!variable;

    // to string
    '' + variable;
    // or
    variable.toString();

    ```
4. Conditional Evaluation

    ```javascript
    // When evaluating if an array has elements,
    // instead of this:
    if (array.length > 0) {

    // ...evaluate truthiness, like this:
    if (array.length) {

    // property check
    if (obj.prop && obj.prop === foo) {

    }

    // always always always use triple equals when evaluating equality
    1 === 1
    ```

5. Naming

    ```javascript
    /*
        camelCase on variables including functions.
        JSON object properties may be exceptions to the rule.
        Especially in event helpers
    */
    var thisIsCamelCase;
    var randomObject = {
        'click #submitButton': randomValue
    };
    ```

6. Misc

    ```javascript
    /*
        If the function has a lot of arguments,
        try adding line breaks to make it more readable
    */

    // Bad
    doThis(thisOne, plusThisOne, true, [thisAlso, thisAlso2]);

    // Good
    doThis(
        thisOne,
        plusThisOne,
        true,
        [thisAlso, thisAlso2]
    );
    ```

    ```javascript

    // Use built-in functions as much as possible

    // Use forEach to traverse an array
    // promotes readability
    array.forEach(function (element, index, array) {

    });

    // Use filter to filter array
    // promotes readability

    array = array.filter(function (element, index, array) {
        return element.property === bar;
    });

    // Use map to modify an array
    // promotes readability

    array = array.map(function (element, index, array) {
        element.created_at = new Date;
        delete element.foo;
        return element;
    });

    // chain forEach, filter, map if possible
    // promotes readability

    array
        .filter(function (element) {
            return element.count > 50;
        })
        .map(function (element) {
            element.count += 100;
            return element;
        })
        .forEach(function (element) {
            foo(element);
        });
        // If lodash is available, use its full potential
    ```
#####Disclaimer: 
  * [Some conventions taken from here](https://github.com/anyTV/JS-conventions)
  * Other conventions were copy pasted from other sources with slight modifications
