# Basic structure

```
CSS
 ├─ SCSS
 │   ├─ assemble
 │   ├─ base
 │   └─ component
 │
 ├─ style.dev.css
 └─ style.prod.css
```

# Frankly 

***
## Render
### once
### compile
### comment
### at-root
### use/used

```SCSS
@use '../frankly/render';

@include render.once('NAME') { ... }

@include render.compile($config) { ... }

@include render.comment('Single line comment');
@include render.comment {
    /* -------------------------
       Custom comment
       ....
    */

@
```
***
