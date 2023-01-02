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

````SCSS
└─ component 
   └─ card
       ├─ _card.scss         // component  
       ├─ _card--news.scss   // variation
       └─ _index.scss
````
 or
````SCSS
└─ component 
   └─ card
       ├─ _card.scss   // component  
       ├─ _news.scss   // variation
       └─ _index.scss  // @forward './card';
                       // @forward './news' as card--*;
````


## Comp



````SCSS
// -------------------------
// Card Component
// -------------------------
@use '../../frankly/comp';


// Component
@mixin card {
  @include comp.create('card') {
    @include comp.context;  
  }
}

// Variation
@mixin card--news {
  @include comp.create('card', 'news') {

    @include comp.context(component-name (min-width: 20rem)) {
    }

  }
}
````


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
}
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
***







