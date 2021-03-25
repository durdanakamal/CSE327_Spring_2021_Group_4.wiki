

# Coding Standards: (Java Script)
### Code Refactoring:
 there are Many parts of WordPress code structure for JavaScript are inconsistent in their style. WordPress is working to gradually improve this,so the code will be clean and easy to read of a glance.While the coding standards are important, refactoring older.js files simply to conform to the standards is not an urgent issue. “Whitespace-only” patches for older files are strongly dishearten. here we needed for formatting and styling JavaScript code to maintain the same code consistency as the WordPress standards provide for core PHP,HTMLand CSS code.

### Semicolons :
 Never rely on Automatic Semicolon Insertion (ASI).terminate statements with a ;,even when it is considered optional.
### Spacing:
Use spaces liberally throughout your code. “When in doubt, space it out.”
These rules encourage liberal spacing for improved developer readability.The minification of the  process creates a file that is optimized for browsers to read and process.

* If/else/try blocks should always use braces,and always go on multiple lines.
*Any,and ;must not have preceding space.
* No filler spaces in empty constructs (e.g.,{},[],fn()).
* There would be a new line at the end of each file.
* ! negation operator should have a following space.

### Type Checks :
* String:typeof object === 'string'
* Number:typeof object === 'number'
* Boolean:typeof object === 'boolean'
* Object:typeof object === 'object' or _.isObject( object )
* Function: _.isFunction( object ) or jQuery.isFunction( object )
* Element:object.nodeType or _.isElement( object )
* null:object === null


### Strings:
Use single-quotes for string literals:> 
1.  var myStr = 'strings should be contained in single quotes';> 
When a string contains single quotes, they need to be escaped with a backslash (\):

1. Escape single quotes within strings:> 
'Note the backslash before the \'single quotes\'';
### object:
Object declarations made on a single line if they are short.When an object declaration is  long to fit in one line,there must be one property per line. Property names only need to be quoted if they are reserved words or contain special characters. When an object or array is too long to fit on one line, each member must be placed on its own line and each line ended by a comma.
example:
     
      var map = {
       ready: 9,
       when: 4,
       'you are': 15
};

// Acceptable for small objects
var map = { ready: 9, when: 4, 'you are': 15 };

// Bad
   
       var map = { ready: 9,
        when: 4, 'you are': 15 };
