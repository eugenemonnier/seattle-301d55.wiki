## EJS
* A templating language that generates HTML markup using vanilla JavaScript. Using EJS files like index.ejs means you wouldn't use an index.html file for your website.

### Benefits of EJS
* Faster development time. No need to preprocess your data to render it properly.
* Caches intermediate JS functions for fast execution.
* Uses plain JS errors, making it easier to debug.
* Support from active community.

### Tags
* `<%` 'Scriptlet' tag, for control-flow, no output
* `<%_` ‘Whitespace Slurping’ Scriptlet tag, strips all whitespace before it
* `<%=` Outputs the value into the template (HTML escaped)
* `<%-` Outputs the unescaped value into the template
* `<%#` Comment tag, no execution, no output
* `<%%` Outputs a literal '<%'
* `%>` Plain ending tag
* `-%>` Trim-mode ('newline slurp') tag, trims following newline
* `_%>` ‘Whitespace Slurping’ ending tag, removes all whitespace after it
*(Can change the delimiter character from % to any other character using the delimiter option below)*

### CLI commands
* `cache` Compiled functions are cached, requires `filename`
* `filename` Used by `cache` to key caches, and for includes
* `context` Function execution context
* `compileDebug` When `false` no debug instrumentation is compiled
* `client` Returns standalone compiled function
* `delimiter` Character to use with angle brackets for open/close
* `debug` Output generated function body
* `_with` Whether or not to use `with() {}` constructs. If `false` then the locals will be stored in the locals object.
* `localsName` Name to use for the object storing local variables when not using `with` Defaults to locals
* `rmWhitespace` Remove all safe-to-remove whitespace, including leading and trailing whitespace. It also enables a safer version of `-%>` line slurping for all scriptlet tags (it does not strip new lines of tags in the middle of a line).
* `escape` The escaping function used with `<%=` construct. It is used in rendering and is `.toString()`ed in the generation of client functions. (By default escapes XML).
* `outputFunctionName` Set to a string (e.g., `'echo'` or `'print'`) for a function to print output inside scriptlet tags.
* `async` When `true`, EJS will use an async function for rendering. (Depends on async/await support in the JS runtime.

## EJS Partials
* For reusable sections of the website that will be the same across different pages, partial EJS files can be used inside the main EJS for that page using `<%- include(PARTIAL_FILE)%>`.

### Includes
* Relative to the template with the `include` call.
* Uses the template of the called EJS file inside inside the EJS where the include was called.