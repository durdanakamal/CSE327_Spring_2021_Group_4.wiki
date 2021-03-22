>>  1. * 
> ***
Coding Standards: (Java Script)

###Code Refactoring:
Many parts of the WordPress code structure for JavaScript are inconsistent in their style. WordPress is working to gradually improve this, so the code will be clean and easy to read at a glance..While the coding standards are important, refactoring older .js files simply to conform to the standards is not an urgent issue. “Whitespace-only” patches for older files are strongly discouraged.
###Spacing :
Use spaces liberally throughout your code. “When in doubt, space it out.”
These rules encourage liberal spacing for improved developer readability. The minification process creates a file that is optimized for browsers to read and process.
*Indentation with tabs.
*No whitespace at the end of line or on blank lines.
*Lines should usually be no longer than 80 characters, and should not exceed 100 (counting tabs as 4 spaces). This is a “soft” rule, but long lines generally indicate unreadable or disorganized code.
*If/else/for/while/try  blocks should always use braces, and always go on multiple lines.
*Unary special-character operators (e.g., ++, --) must not have space next to their operand.
*Any , and ; must not have preceding space.
*Any ; used as a statement terminator must be at the end of the line.
*Any : after a property name in an object definition must not have preceding space.
*The ? and : in a ternary conditional must have space on both sides.
*No filler spaces in empty constructs (e.g., {}, [], fn()).
*There should be a new line at the end of each file.
*Any ! negation operator should have a following space.

###Semicolons :
Use them. Never rely on Automatic Semicolon Insertion (ASI).
###Objects :
Object declarations can be made on a single line if they are short (remember the line length guidelines). When an object declaration is too long to fit on one line, there must be one property per line. Property names only need to be quoted if they are reserved words or contain special characters:
Objects and arrays can be declared on a single line if they are short (remember the line length guidelines). When an object or array is too long to fit on one line, each member must be placed on its own line and each line ended by a comma.


###Declaring Variables With var :
Each function should begin with a single comma-delimited var statement that declares any local variables necessary. If a function does not declare a variable using var, that variable can leak into an outer scope (which is frequently the global scope, a worst-case scenario), and can unwittingly refer to and modify that data.
Assignments within the var statement should be listed on individual lines, while declarations can be grouped on a single line. Any additional lines should be indented with an additional tab. Objects and functions that occupy more than a handful of lines should be assigned outside of the var statement, to avoid over-indentation.


// Good
var k, m, length,
    // Indent subsequent lines by one tab
    value = 'WordPress';
 
// Bad
var foo = true;
var bar = false;
var a;
var b;
var c;


###Naming Conventions:
Variable and function names should be full words, using camel case with a lowercase first letter. This is an area where this standard differs from the Names should be descriptive, but not excessively so. Exceptions are allowed for iterators, such as the use of i to represent the index in a loop.
Class Definitions: 
Constructors intended for use with new should have a capital first letter (UpperCamelCase).
A class defiations  must use the UpperCamelCase convention, regardless of whether it is intended to be used with new construction.


class Earth {
    static addHuman( human ) {
        Earth.humans.push( human );
    }
 
    static getHumans() {
        return Earth.humans;
    }
}
 
Earth.humans = [];

###Type Checks :
These are the preferred ways of checking the type of an object:
*String: typeof object === 'string'
*Number: typeof object === 'number'
*Boolean: typeof object === 'boolean'
*Object: typeof object === 'object' or _.isObject( object )
*Plain Object: jQuery.isPlainObject( object )
*Function: _.isFunction( object ) or jQuery.isFunction( object )
*Array: _.isArray( object ) or jQuery.isArray( object )
*Element: object.nodeType or _.isElement( object )
*null: object === null
*null or undefined: object == null
*undefined:

– Global Variables: `typeof variable === ‘undefined’`
– Local Variables: `variable === undefined`
– Properties: `object.prop === undefined`
– Any of the above: `_.isUndefined( object )`
Anywhere Backbone or Underscore are already used, you are encouraged to use underscore js‘s type checking methods over jQuery’s.
###Strings :
Use single-quotes for string literals:
1	var myStr = 'strings should be contained in single quotes';
When a string contains single quotes, they need to be escaped with a backslash (\):
1
2	// Escape single quotes within strings:
'Note the backslash before the \'single quotes\'';
* 