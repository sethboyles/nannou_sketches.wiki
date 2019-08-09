https://docs.rs/nannou/0.9.0/nannou/draw/struct.Draw.html
# Introduction

In this tutorial we will be exploring drawing 2D shapes with nannou.  We will cover drawing basic lines, simple polygons (e.g. ellipses, rectangles, etc.), and more complex polygons (wherein you supply arbitrary vertexes to create almost whatever shape you'd like!)

To begin with, we will need a Rust file to work with.  You can work with a file you already have, or copy the following into new file: 

```
# File contents here:



```

For the purposes of this tutorial, we will only be editing the `draw` function.


# Simple shapes

To start with, we will try drawing an ellipse.  Inside your `draw` function, add the following:

```
  draw.ellipse(10.0);
```

and run your file.  (if you haven't already, you will need to add this file to your Cargo.toml file)

You should a new window with something that looks like this:

**[insert ellipse image here]**

Already we have a circle!  Drawing simple shapes is this easy with Nannou, and there is more we can do with our circle.  Let's try changing the color:

``` 


Outline:

1.  File setup
1.  Draw simple shape (ellipse, rect, lines, list of simple calls)
1.  Draw custom shape and lines

## Get a color
`let rgba = srgba(1.0, 1.0, 1.0, 0.0)`

or 

## Drawing a line

```
draw.line().start(pt2(1.0, 1.0))
           .end(pt2(10.0, 1.0))
           .thickness(10.0)
           .color(WHITE):w

```
1.  Transforming custom shapes and lines
