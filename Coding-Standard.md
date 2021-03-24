

# Coding Standards: (Java Script)
### Code Refactoring:
Many parts of the WordPress code structure for JavaScript are inconsistent in their style. WordPress is working to gradually improve this, so the code will be clean and easy to read at a glance
***
.While the coding standards are important, refactoring older .js files simply to conform to the standards is not an urgent issue. “Whitespace-only” patches for older files are strongly discouraged.

### Semicolons :
Use them. Never rely on Automatic Semicolon Insertion (ASI).
### Spacing:
Use spaces liberally throughout your code. “When in doubt, space it out.”
These rules encourage liberal spacing for improved developer readability. The minification process creates a file that is optimized for browsers to read and process.
* Indentation with tabs
* If/else/for/while/try  blocks should always use braces, and always go on multiple lines.
* Any , and ; must not have preceding space.
* No filler spaces in empty constructs (e.g., {}, [], fn()).

### Type Checks :
* String: typeof object === 'string'
* Number: typeof object === 'number'
* Boolean: typeof object === 'boolean'
* Object: typeof object === 'object' or _.isObject( object )
* Function: _.isFunction( object ) or jQuery.isFunction( object )
* Element: object.nodeType or _.isElement( object )
* null: object === null


### Strings:
Use single-quotes for string literals:
1	var myStr = 'strings should be contained in single quotes';
***

When a string contains single quotes, they need to be escaped with a backslash (\):
***


2	// Escape single quotes within strings:
***

'Note the backslash before the \'single quotes\'';

