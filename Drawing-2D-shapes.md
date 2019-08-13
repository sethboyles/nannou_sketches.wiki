https://docs.rs/nannou/0.9.0/nannou/draw/struct.Draw.html
# Introduction

In this tutorial we will be exploring drawing 2D shapes with Nannou.  We will cover drawing basic lines, simple polygons (e.g. ellipses, rectangles, etc.), and more complex polygons (where you can create whatever shape you'd like)!

To begin with, we will need a Nannou project file to work with.  Copy the following into new file: 

```
use nannou::prelude::*;

fn main() {
    nannou::sketch(view);
}

fn view(app: &App, frame: &Frame) {
    // Prepare to draw.
    let draw = app.draw();

    // Clear the background to purple.
    draw.background().color(PLUM);

    // Draw a blue ellipse with default size and position.
    draw.ellipse().color(STEELBLUE);

    // Write to the window frame.
    draw.to_frame(app, &frame).unwrap();
}
```

You can also find this file, and other useful examples, in the the [examples](https://github.com/nannou-org/nannou/tree/master/examples) directory of the Nannou source repository.


# Drawing simple shapes

Let's try running the file!  (if you haven't already, you will need to add this file to your Cargo.toml file)

You should a new window with something that looks like this:

**[insert ellipse image here]**

As you can see, we are already rendering a circle on our canvas.  As you may have guessed, the line of code responsible for creating a circle is this the call to the `ellipse` method:

```
draw.ellipse().color(STEELBLUE);
```

There are many ways we can alter our circle here.  Let's start with changing the size:

```
draw.ellipse().color(STEELBLUE)
              .w(300.0)
              .h(200.0);
```

The `w` function here changes the width of the ellipse to 300 pixels, and the `h` function also changes the height to 200.0 pixels. You should see what we would more colloquially refer to as an ellipse.  
 
We can also change the position of our ellipse with the `x_y` method:

```
draw.ellipse().color(STEELBLUE)
              .w(300.0)
              .h(200.0)
              .x_y(200.0, -100.0);
```


As you can see, we edit our ellipse by chaining together different methods which will change one or more properties of our shape.  This is called the **Builder** pattern.  The call to `draw.ellipse()` returns an object of type `Drawing<Ellipse>`.  In turn, each call to a builder method, such as `w(300.0)` or `x_y(200.0, -100.0)` in our example above, returns the same instance of our shape. Through a chain of these method calls we are able to build an ellipse with the attributes we want.

There are several more methods we can use to build our ellipse. You can view the documentation for many of these methods [here](https://docs.rs/nannou/0.5.0/nannou/draw/struct.Drawing.html).



### Drawing a Square 
Drawing a square or rectangle uses the same builder pattern that drawing an ellipse does.  In fact, it's similar enough that you can swap out `ellipse` with `rect` in the example above to get a working example:

```
draw.rect().color(STEELBLUE)
           .w(300.0)
           .h(200.0);
```

You will see an image like this: 

[**insert rect image here**]


In addition to `rect`, you can also use the `quad` method, which is for drawing quadrilaterals. This function is similar to `rect`, but you can also choose to supply your own coordinates for your shape.  Try the following:

```
    let point1 = pt2(-10.0, -20.0);
    let point2 = pt2(10.0, -30.0);
    let point3 = pt2(15.0, 40.0);
    let point4 = pt2(-20.0, 35.0);

    draw.quad()
        .color(STEELBLUE)
        .w(300.0)
        .h(200.0)
        .points(point1, point2, point3, point4); 
```  

You should see the following: 

[**insert quad screenshot here**]

Additionally, there is one more simple shape method: `tri`, for drawing triangles.  It behave similarly to `quad`, where you can supply your own coordinates to decide how the shape looks.  Try it out!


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
           .color(WHITE)
```

1.  Transforming custom shapes and lines
