# EJS Partials

EJS Partials for HTML can be thought of as analogous to functions for JavaScript.  Partials are used for parts of pages that will be appearing in multiple places on the site.

Partials are ejs templates that are included in there own files.

To reference a partial to be included in another EJS template use `<%- include(PARTIAL_FILE) %>` where `PARTIAL_FILE` is the file to be included with the path relative to the template file it is referenced from.
