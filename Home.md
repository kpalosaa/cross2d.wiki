# Cross2D

<table>
<tbody>
<tr>
<td><a href="#capstyle">CapStyle</a></td>
<td><a href="#cross2dview">Cross2DView</a></td>
</tr>
<tr>
<td><a href="#drawingunit">DrawingUnit</a></td>
<td><a href="#fontstyle">FontStyle</a></td>
</tr>
<tr>
<td><a href="#icontext">IContext</a></td>
<td><a href="#ifont">IFont</a></td>
</tr>
<tr>
<td><a href="#iimage">IImage</a></td>
<td><a href="#ipath">IPath</a></td>
</tr>
<tr>
<td><a href="#joinstyle">JoinStyle</a></td>
<td><a href="#mathhelper">MathHelper</a></td>
</tr>
</tbody>
</table>


## CapStyle

Line cap style.

### Flat

Flat caps.

### Round

rounded caps.

### Square

Square caps.


## Cross2DView

Base class for creating Xamarin Forms custom control.

### CreateFont(size, fontFamily, style)

Create font.

| Name | Description |
| ---- | ----------- |
| size | *System.Int32*<br>Font size in resolution independent units. |
| fontFamily | *System.String*<br>Font family name. Default is the platform specific default font family. |
| style | *Cross2D.FontStyle*<br>Font style. Default is regular font. |

#### Returns

Font

### CreateFont(namedSize, style)

Create named size font with platform specific default font family.

| Name | Description |
| ---- | ----------- |
| namedSize | *Xamarin.Forms.NamedSize*<br>Named size. Default is platform specific default named size. |
| style | *Cross2D.FontStyle*<br>Font style. Default is regular font. |

#### Returns

Font

### CreateImage(source)

Create image. Supported image source is currently embedded resource.

| Name | Description |
| ---- | ----------- |
| source | *Xamarin.Forms.ImageSource*<br>Image source. |

#### Returns

Image

### CreatePath

Create path. Path can be modified until the first drawing. After that it's locked and modification is not allowed.

#### Returns

Path

### Invalidate

Invalidate control to repaint.

### IsCreated

Is control created and ready for drawing.

### OnCreated

Called when control is ready for resource creation (fonts, images).

### OnDeleted

Called when control is destroying and resources should be freed.

### OnDraw(context)

Called when control should be repainted.

| Name | Description |
| ---- | ----------- |
| context | *Cross2D.IContext*<br>Drawing context. |


## DrawingUnit

Drawing unit. Try to use Dip when possible. It ensures the best results with different resolutions, display sizes and platforms.

### Dip

Resolution and display size independent units.

### Pixel

Pixels. This is not guaranteed to be exact physical pixels on all platforms.


## FontStyle

Font style.

### Bold

Bold.

### Italic

Italic.


## IContext

Drawing context. This is where all the drawing happens. Drawing unit is the resolution independent platform specific unit except on Android where it is pixels.

### Clear

Clear entire control.

### Color

Current drawing and filling color.

### DipToPixel(dip)

Convert dips to pixels.

| Name | Description |
| ---- | ----------- |
| dip | *System.Single*<br>Dips. |

#### Returns

Pixels

### DipToPixel(dip)

Convert dips to pixels.

| Name | Description |
| ---- | ----------- |
| dip | *Xamarin.Forms.Size*<br>Dips. |

#### Returns

Pixels

### DrawCircle(xCenter, yCenter, radius)

Draw circle.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the circle. |
| yCenter | *System.Single*<br>Y coordinate of the center of the circle. |
| radius | *System.Single*<br>Radius. |

### DrawEllipse(xCenter, yCenter, hRadius, vRadius)

Draw ellipse.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the circle. |
| yCenter | *System.Single*<br>Y coordinate of the center of the circle. |
| hRadius | *System.Single*<br>Horizontal radius. |
| vRadius | *System.Single*<br>Vertical radius. |

### DrawImage(image, x, y, unit)

Draw image.

| Name | Description |
| ---- | ----------- |
| image | *Cross2D.IImage*<br>Image. |
| x | *System.Single*<br>X coordinate of the upper left corner. |
| y | *System.Single*<br>Y coordinate of the upper left corner. |
| unit | *Cross2D.DrawingUnit*<br>Drawing unit. |

### DrawImage(image, x, y, width, height, aspect)

Scale and draw image.

| Name | Description |
| ---- | ----------- |
| image | *Cross2D.IImage*<br>Image. |
| x | *System.Single*<br>X coordinate of the upper left corner. |
| y | *System.Single*<br>Y coordinate of the upper left corner. |
| width | *System.Single*<br>Image width. |
| height | *System.Single*<br>Image height. |
| aspect | *Xamarin.Forms.Aspect*<br>Aspect of the image. |

### DrawLine(x1, y1, x2, y2)

Draw line.

| Name | Description |
| ---- | ----------- |
| x1 | *System.Single*<br>X coordinate of the starting point. |
| y1 | *System.Single*<br>Y coordinate of the starting point. |
| x2 | *System.Single*<br>X coordinate of the ending point. |
| y2 | *System.Single*<br>Y coordinate of the ending point. |

### DrawPath(path, x, y)

Draw the path.

| Name | Description |
| ---- | ----------- |
| path | *Cross2D.IPath*<br>Path. |
| x | *System.Single*<br>X coordinate of the starting point. |
| y | *System.Single*<br>Y coordinate of the starting point. |

### DrawRect(x, y, width, height)

Draw rectangle.

| Name | Description |
| ---- | ----------- |
| x | *System.Single*<br>X coordinate of the upper left corner. |
| y | *System.Single*<br>Y coordinate of the upper left corner. |
| width | *System.Single*<br>Width. |
| height | *System.Single*<br>Height. |

### DrawText(text, x, y, width, height, hAlignment, vAlignment)

Draw text inside the specified box with specified alignments.

| Name | Description |
| ---- | ----------- |
| text | *System.String*<br>Text. |
| x | *System.Single*<br>X coordinate of the box. |
| y | *System.Single*<br>Y coordinate of the box. |
| width | *System.Single*<br>Width of the box. |
| height | *System.Single*<br>Height of the box. |
| hAlignment | *Xamarin.Forms.TextAlignment*<br>Horizontal text alignment. |
| vAlignment | *Xamarin.Forms.TextAlignment*<br>Vertical text alignment. |

### DrawText(text, x, y)

Draw text.

| Name | Description |
| ---- | ----------- |
| text | *System.String*<br>Text. |
| x | *System.Single*<br>X coordinate of the upper left corner of the text. |
| y | *System.Single*<br>Y coordinate of the upper left corner of the text. |

### FillCircle(xCenter, yCenter, radius)

Fill circle.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the circle. |
| yCenter | *System.Single*<br>Y coordinate of the center of the circle. |
| radius | *System.Single*<br>Radius. |

### FillEllipse(xCenter, yCenter, hRadius, vRadius)

Fill ellipse.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the circle. |
| yCenter | *System.Single*<br>Y coordinate of the center of the circle. |
| hRadius | *System.Single*<br>Horizontal radius. |
| vRadius | *System.Single*<br>Vertical radius. |

### FillPath(path, x, y)

Fill the path.

| Name | Description |
| ---- | ----------- |
| path | *Cross2D.IPath*<br>Path. |
| x | *System.Single*<br>X coordinate of the starting point. |
| y | *System.Single*<br>Y coordinate of the starting point. |

### FillRect(x, y, width, height)

Fill rectangle.

| Name | Description |
| ---- | ----------- |
| x | *System.Single*<br>X coordinate of the upper left corner. |
| y | *System.Single*<br>Y coordinate of the upper left corner. |
| width | *System.Single*<br>Width. |
| height | *System.Single*<br>Height. |

### Height

Drawing context height.

### MeasureText(text)

Measure text size.

| Name | Description |
| ---- | ----------- |
| text | *System.String*<br>Text. |

#### Returns

Size

### PixelToDip(pixel)

Convert pixels to dips.

| Name | Description |
| ---- | ----------- |
| pixel | *System.Single*<br>Pixels. |

#### Returns

Dips

### PixelToDip(pixel)

Convert pixels to dips.

| Name | Description |
| ---- | ----------- |
| pixel | *Xamarin.Forms.Size*<br>Pixels. |

#### Returns

Dips

### Restore

Restore transform matrix.

### Rotate(angle)

Rotate current transform matrix.

| Name | Description |
| ---- | ----------- |
| angle | *System.Single*<br>Angle in radians. |

### Save

Save current transform matrix.

### Scale(dx, dy)

Scale current transform matrix.

| Name | Description |
| ---- | ----------- |
| dx | *System.Single*<br>X amount of scale. |
| dy | *System.Single*<br>Y amount of scale. |

### SetFont(font)

Set the current font.

| Name | Description |
| ---- | ----------- |
| font | *Cross2D.IFont*<br>Font. |

### StrokeCapStyle

Current stroke cap style.

### StrokeJoinStyle

Current stroke join style.

### StrokeWidth

Current stroke width.

### Translate(sx, sy)

Translate current transform matrix.

| Name | Description |
| ---- | ----------- |
| sx | *System.Single*<br>X amount of translate. |
| sy | *System.Single*<br>Y amount of translate. |

### Width

Drawing context width.


## IFont

Font.


## IImage

Image.

### Height

Image height in pixels.

### Size

Image size in pixels.

### Source

Image source. Supported image source is currently embedded resource.

### Width

Image width in pixels.


## IPath

Path. Path can be modified until the first drawing. After that it's locked and modification is not allowed.

### AddArc(xCenter, yCenter, radius, startAngle, endAngle)

Add arc. This should start from the current point.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the arc. |
| yCenter | *System.Single*<br>Y coordinate of the center of the arc. |
| radius | *System.Single*<br>Arc radius. |
| startAngle | *System.Single*<br>Start angle in radians. |
| endAngle | *System.Single*<br>End angle in radians. |

### AddCircle(xCenter, yCenter, radius)

Add circle and close the figure. Previous figure should be closed before calling this function.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the circle. |
| yCenter | *System.Single*<br>Y coordinate of the center of the circle. |
| radius | *System.Single*<br>Radius. |

### AddEllipse(xCenter, yCenter, hRadius, vRadius)

Add ellipse and close the figure. Previous figure should be closed before calling this function.

| Name | Description |
| ---- | ----------- |
| xCenter | *System.Single*<br>X coordinate of the center of the circle. |
| yCenter | *System.Single*<br>Y coordinate of the center of the circle. |
| hRadius | *System.Single*<br>Horizontal radius. |
| vRadius | *System.Single*<br>Vertical radius. |

### AddLine(x, y)

Add line from the current point to the specified point.

| Name | Description |
| ---- | ----------- |
| x | *System.Single*<br>X coordinate. |
| y | *System.Single*<br>Y coordinate. |

### AddRect(x, y, width, height)

Add rectangle and close the figure. Previous figure should be closed before calling this function.

| Name | Description |
| ---- | ----------- |
| x | *System.Single*<br>X coordinate of the upper left corner. |
| y | *System.Single*<br>Y coordinate of the upper left corner. |
| width | *System.Single*<br>Width. |
| height | *System.Single*<br>Height. |

### BeginFigure(x, y)

Begin a new figure.

| Name | Description |
| ---- | ----------- |
| x | *System.Single*<br>X coordinate where to start the figure. |
| y | *System.Single*<br>Y coordinate where to start the figure. |

### EndFigure(close)

End the figure.

| Name | Description |
| ---- | ----------- |
| close | *System.Boolean*<br>Set true to join the last point to the starting point as a line. |


## JoinStyle

Line joint style.

### Bevel

Beveled vertices.

### Miter

Regular angular vertices.

### Round

Rounded vertices.


## MathHelper

Helper functions.

### ConvertDegToRad(degrees)

Convert degrees to radians

| Name | Description |
| ---- | ----------- |
| degrees | *System.Single*<br>Value in degrees. |

#### Returns

Value in radians

### ConvertRadToDeg(radians)

Convert radians to degrees.

| Name | Description |
| ---- | ----------- |
| radians | *System.Single*<br>Value in radians. |

#### Returns

Value in degrees

### DegToRad

Multiply by this to convert degrees to radians.

### RadToDeg

Multiply by this to convert radians to degrees.

