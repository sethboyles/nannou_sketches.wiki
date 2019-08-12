https://docs.rs/nannou/0.9.0/nannou/draw/struct.Draw.html
# Introduction

In this tutorial we will be exploring drawing 2D shapes with nannou.  We will cover drawing basic lines, simple polygons (e.g. ellipses, rectangles, etc.), and more complex polygons (wherein you supply arbitrary vertexes to create  whatever shape you'd like!)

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

The `w` function here changes the width of the ellipse to 300 pixels, and the `h` function also changes the height to 200.0 pixels. You should see what we would colloquially identify as an ellipse, a 'squashed' circle. 
 
We can also change the position of our ellipse with the `x_y` method:

```
draw.ellipse().color(STEELBLUE)
              .w(300.0)
              .h(200.0)
              .x_y(200.0, -100.0);
```


As you can see, we edit our ellipse by chaining together different methods which will change one or more properties of our shape.




### Drawing a Square 
Drawing a square or rectangle is similar to drawing an ellipse, but with some different methods.  Try this:

```
  draw.rect()
      .x_y(50, 50)
       
      .color(RED)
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
           .color(WHITE)
```

1.  Transforming custom shapes and lines
