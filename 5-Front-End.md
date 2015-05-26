## Compiling Css

Once you have Sass and Compass installed, you need to install _Susy_ and _Breakpoint_ from the command line.   
$ sudo gem install compass    
$ sudo gem install susy   
$ sudo gem install breakpoint   

## Grid

The website grid uses _Susy_ and allows all columns (even nested ones) to have the same gutter width.   
There is 3 different grids depending on the view port : 5 columns (1300px > 950px), 4 columns (950px > 500px), 2 columns (500px > 0)    
The elements should be in a div with the class _container_.    
elements classes exemple: .col5__span2of3    
Meaning: In a grid of 5 columns, the element, nested inside a 3 columns div, spans over 2 columns.    
`use : <div class="col5__span2of3 col4__span2of4 col2__span2of2 image-grid">  `  
the class _.last_ can be added if the div is span over the last column (no-right margin) or the mixin _@include last_ can be added in the element style (for instance if the div spans only over the last column at certain breakpoints)     