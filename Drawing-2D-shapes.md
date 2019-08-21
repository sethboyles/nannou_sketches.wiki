# Drawing 2D Shapes

In this tutorial we explore drawing 2D shapes with Nannou.  We will cover drawing basic lines, simple polygons (e.g. ellipses, rectangles, etc.), and more complex polygons (where you can create whatever shape you'd like)!

To begin with, we will need a Nannou project file to work with.  Copy the following into new file: 

```rust,no_run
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

## Drawing Simple Shapes

Let's try running the file!  (if you haven't already, you will need to add this file to your Cargo.toml file)

You should a new window with something that looks like this:

![A simple circle](./images/2d-shape-circle.png)

As you can see, we are already rendering a circle on our canvas.  As you may have guessed, the line of code responsible for creating a circle is this the call to the `ellipse` method:

```rust,no_run
draw.ellipse().color(STEELBLUE);
```

There are many ways we can alter our circle here.  Let's start with changing the size:

```rust,no_run
draw.ellipse().color(STEELBLUE)
              .w(300.0)
              .h(200.0);
```

The `w` function here changes the width of the ellipse to 300 pixels, and the `h` function also changes the height to 200.0 pixels. You should see what we would more colloquially refer to as an ellipse.  

We can also change the position of our ellipse with the `x_y` method:

```rust,no_run
draw.ellipse().color(STEELBLUE)
              .w(300.0)
              .h(200.0)
              .x_y(200.0, -100.0);
```

![An ellipse](./images/2d-shape-ellipse.png)

As you can see, we edit our ellipse by chaining together different methods which will change one or more properties of our shape.  This is called the **Builder** pattern.  The call to `draw.ellipse()` returns an object of type `Drawing<Ellipse>`.  In turn, each call to a builder method, such as `w(300.0)` or `x_y(200.0, -100.0)` in our example above, returns the same instance of our shape. Through a chain of these method calls we are able to build an ellipse with the attributes we want.

There are several more methods we can use to build our ellipse. You can view the documentation for many of these methods [here](https://docs.rs/nannou/0.5.0/nannou/draw/struct.Drawing.html).

### Drawing Rectangles and Quadrilaterals 
Drawing a square or rectangle uses the same builder pattern that drawing an ellipse does.  In fact, it's similar enough that you can swap out `ellipse` with `rect` in the example above to get a working example:

```rust,no_run
draw.rect().color(STEELBLUE)
           .w(300.0)
           .h(200.0);
```

You will see an image like this: 

![A rectangle](./images/2d-shape-rect.png)

In addition to `rect`, you can also use the `quad` method, which is for drawing quadrilaterals. This function is similar to `rect`, but you can also choose to supply your own coordinates for your shape.  Try the following:

```rust,no_run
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

![A quadrilateral with custom defined points](./images/2d-shape-quad.png)

The `pt2` method above will create a point object that represents a point in XY coordinate space, like a graph. Nannou's coordinate system places (0,0) at the center of the window. This is **not** like many other graphical creative coding frameworks, which place (0,0) at the upper-leftmost position of the window. 

Note that while the `Drawing` builder objects for different shapes share many of the same builder methods, they do not share all of them.  Trying to use the method `points` on an instance of an `Drawing<Ellipse>`, for example, will raise an error.  

### Drawing a Triangle
Additionally, there is one more simple shape method: `tri`, for drawing triangles.  It behaves similarly to `quad`, where you can supply your own coordinates to decide how the shape looks.  Try it out!

![A triangle](./images/2d-shape-tri.png)

## Drawing Lines
Instead of drawing polygons, you may want to draw lines
## Drawing Custom Polygons
TODO

## Concluding Remarks

In this tutorial, we learned about the four basic methods for drawing polygons with Nannou:
 `draw.ellipse()`, `draw.rect()`, `draw.quad()`, and `draw.tri()`.  You can view the documentation for the different `Drawing` objects these return here:
* [Ellipse](https://docs.rs/nannou/latest/nannou/draw/properties/primitive/ellipse/struct.Ellipse.html)
* [Rect](https://docs.rs/nannou/latest/nannou/draw/properties/primitive/rect/struct.Rect.html)
* [Quad](https://docs.rs/nannou/latest/nannou/draw/properties/primitive/quad/struct.Quad.html)
* [Tri](https://docs.rs/nannou/latest/nannou/draw/properties/primitive/tri/struct.Tri.html)

This is not the limit of 2D Drawing with Nannou.  In future tutorials, we will cover drawing simple lines, polylines, and complex polygons.  Happy coding!
