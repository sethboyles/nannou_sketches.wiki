https://docs.rs/nannou/0.9.0/nannou/draw/struct.Draw.html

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
