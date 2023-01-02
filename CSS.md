# Basic structure

```SCSS
CSS
 ├─ SCSS
 │   ├─ assemble    // A assemble and compile
 │   ├─ base        // B basic tag styling (reset, input, button,...)
 │   ├─ component   // C component styling (card, accordion, sidebar,...) 
 │   │
 │   ├─ frankly     // frankly   
 │   ├─ layout      // layout   
 │   ├─ theme       // theme   
 │   └─ typography  // typography   
 │
 ├─ style-dev.css
 └─ style-prod.css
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
## Core
### cast

  ### color
  ### list
  ### map
  ### math
  ### selector
  ### string



