# CSharp_Script.Raylib (a framework created by IT4.)

**Write clean, concise, scripting-style C# for 2D and 3D graphics, games, and multimedia.**

Raylib is a simple and powerful library for creating games, graphics, and interactive applications. However, working directly with its API can involve repetitive method calls and longer names.

`CSharp_Script.Raylib` is a lightweight framework created by IT4 (@it4a) that provides a collection of convenient utility methods through one simple static class: `csRay`.

Create windows, draw shapes, handle keyboard and mouse input, play audio, manage textures, work with cameras, detect collisions, and build 3D scenes using shorter, readable methods.

Built on top of Raylib-cs, it keeps the flexibility of Raylib while providing a more concise C# scripting experience.

## ✨ Why CSharp_Script.Raylib?

- **Concise syntax:** Use shorter, readable method names for common Raylib operations.
- **2D and 3D support:** Draw shapes, sprites, models, and 3D primitives.
- **Input handling:** Easily check keyboard, mouse, and gamepad states.
- **Audio support:** Load and control sound effects and music.
- **Window management:** Control window size, position, fullscreen, and monitors.
- **Camera utilities:** Create and manipulate 2D and 3D cameras.
- **Collision detection:** Convenient collision checks for 2D and 3D objects.
- **Raylib compatibility:** Uses Raylib types such as `Vector2`, `Vector3`, `Color`, `Texture2D`, and `Camera3D`.
- **Lightweight wrappers:** Most methods directly call the underlying Raylib-cs APIs.

## ⚡ Before VS After

### Standard Raylib-cs

```csharp
using Raylib_cs;

Raylib.InitWindow(800, 450, "My Game");
Raylib.SetTargetFPS(60);

while (!Raylib.WindowShouldClose())
{
    Raylib.BeginDrawing();

    Raylib.ClearBackground(Color.Black);

    Raylib.DrawText(
        "Hello, world!",
        300,
        200,
        30,
        Color.White
    );

    Raylib.EndDrawing();
}

Raylib.CloseWindow();
```

### With CSharp_Script.Raylib

```csharp
using Raylib_cs;
using CSharp_Script.Raylib;
using static CSharp_Script.Raylib.csRay;

newWindow(800, 450, "My Game");
setFPS(60);

while (!shouldClose)
{
    beginDrawing();

    clearBG(black);

    drawText("Hello, world!", 300, 200, 30, white);

    endDrawing();
}

closeWindow();
```

Less boilerplate. Same Raylib functionality.

## 📦 Installation

Install `CSharp_Script.Raylib` from NuGet (automatically includes `Raylib-cs`):

```bash
dotnet add package CSharp_Script.Raylib
```

Or using the NuGet Package Manager:

```powershell
Install-Package CSharp_Script.Raylib
```


## 🚀 Quick Start

There are two ways to use the library.

### Option 1: Prefixed style

Use `csRay.` before each method.

```csharp
using Raylib_cs;
using CSharp_Script.Raylib;
using System.Numerics;

csRay.newWindow(800, 450, "My Game");
csRay.setFPS(60);

while (!csRay.shouldClose)
{
    csRay.beginDrawing();

    csRay.clearBG(csRay.black);

    csRay.drawCircle(
        400,
        225,
        50,
        csRay.blue
    );

    csRay.endDrawing();
}

csRay.closeWindow();
```

### Option 2: Scripting style

Import the static class globally:

```csharp
global using static CSharp_Script.Raylib.csRay;
```

Now you can call methods directly:

```csharp
using Raylib_cs;

newWindow(800, 450, "My Game");
setFPS(60);

while (!shouldClose)
{
    beginDrawing();

    clearBG(black);

    drawCircle(400, 225, 50, blue);

    endDrawing();
}

closeWindow();
```

## 📚 API Reference

All methods and properties below belong to the static class `CSharp_Script.Raylib.csRay`.

Examples use the `csRay.` prefix, but you can omit it when using `global using static`.

The library exposes Raylib-cs types directly, so you can use types from `Raylib_cs` and `System.Numerics` alongside its methods.

### 📐 Types & Constructors

| Method | Description |
|---|---|
| `csRay.vec2(x, y)` | Creates a `Vector2`. |
| `csRay.vec3(x, y, z)` | Creates a `Vector3`. |
| `csRay.rect(x, y, width, height)` | Creates a `Rectangle`. |
| `csRay.camera2D(offset, target, rotation, zoom)` | Creates a `Camera2D`. |
| `csRay.camera3D(position, target, up, fovY, projection)` | Creates a `Camera3D`. |

### 🪟 Window

| Method / Property | Description |
|---|---|
| `csRay.newWindow(width, height, title)` | Initializes a window. |
| `csRay.closeWindow()` | Closes the window. |
| `csRay.shouldClose` | Checks whether the window should close. |
| `csRay.isWindowReady` | Checks whether the window is initialized. |
| `csRay.setWindowTitle(title)` | Changes the window title. |
| `csRay.setWindowSize(width, height)` | Changes the window size. |
| `csRay.setWindowPos(x, y)` | Changes the window position. |
| `csRay.setWindowOpacity(opacity)` | Changes window opacity. |
| `csRay.setWindowIcon(image)` | Sets the window icon. |
| `csRay.setWindowMinSize(width, height)` | Sets the minimum window size. |
| `csRay.setWindowMaxSize(width, height)` | Sets the maximum window size. |
| `csRay.toggleFullscreen()` | Toggles fullscreen. |
| `csRay.toggleBorderlessFullscreen()` | Toggles borderless fullscreen. |
| `csRay.maximizeWindow()` | Maximizes the window. |
| `csRay.minimizeWindow()` | Minimizes the window. |
| `csRay.restoreWindow()` | Restores the window. |
| `csRay.setExitKey(key)` | Sets the window exit key. |
| `csRay.setFPS(fps)` | Sets the target FPS. |
| `csRay.isFullscreen` | Checks whether fullscreen is active. |
| `csRay.isWindowFocused` | Checks whether the window is focused. |
| `csRay.isWindowMinimized` | Checks whether the window is minimized. |
| `csRay.isWindowMaximized` | Checks whether the window is maximized. |
| `csRay.isWindowResized` | Checks whether the window was resized. |
| `csRay.screenWidth` / `screenHeight` | Gets screen dimensions. |
| `csRay.renderWidth` / `renderHeight` | Gets render dimensions. |
| `csRay.windowPos` | Gets the window position. |
| `csRay.windowScaleDPI` | Gets the DPI scale. |
| `csRay.monitorCount` | Gets the monitor count. |
| `csRay.currentMonitor` | Gets the current monitor index. |
| `csRay.monitorName(monitor)` | Gets a monitor's name. |
| `csRay.monitorNamePtr(monitor)` | Gets the monitor name pointer. |
| `csRay.monitorPos(monitor)` | Gets monitor position. |
| `csRay.monitorWidth(monitor)` | Gets monitor width. |
| `csRay.monitorHeight(monitor)` | Gets monitor height. |
| `csRay.monitorRefreshRate(monitor)` | Gets monitor refresh rate. |

### 📋 Clipboard

| `csRay.clipboardText` | Gets the current clipboard text as a managed string. |
| `csRay.clipboardTextPtr` | Gets the native clipboard text pointer as an `IntPtr`. |
| `csRay.takeScreenshot(path)` | Saves a screenshot of the current window to a file. |
| `csRay.isFileDropped` | Checks whether files have been dropped onto the window. |
| `csRay.droppedFiles` | Gets the paths of files dropped onto the window. |
| `csRay.droppedImageFiles()` | Gets the paths of dropped image files with supported extensions. |
| `csRay.droppedAudioFiles()` | Gets the paths of dropped audio files with supported extensions. |

**Window Configuration Flags**

Use `setConfigFlags()` before calling `newWindow()` to configure the window at initialization.

| Method / Property | Description |
|---|---|
| `csRay.setConfigFlags(flags)` | Sets window configuration flags. |
| `csRay.vSyncHint` | Enables the VSync hint. |
| `csRay.fullscreenMode` | Starts in fullscreen mode. |
| `csRay.windowResizable` | Allows the window to be resized. |
| `csRay.windowUndecorated` | Creates an undecorated window. |
| `csRay.windowHidden` | Creates a hidden window. |
| `csRay.windowMinimized` | Starts the window minimized. |
| `csRay.windowMaximized` | Starts the window maximized. |
| `csRay.windowUnfocused` | Starts the window unfocused. |
| `csRay.windowTopmost` | Keeps the window above other windows. |
| `csRay.windowAlwaysRun` | Keeps the application running when unfocused. |
| `csRay.windowTransparent` | Requests a transparent window. |
| `csRay.windowHighdpi` | Enables high-DPI support. |
| `csRay.windowMousePassthrough` | Enables mouse passthrough. |
| `csRay.borderlessWindowedMode` | Uses borderless windowed mode. |
| `csRay.msaa4xHint` | Requests 4x MSAA anti-aliasing. |
| `csRay.interlacedHint` | Enables the interlaced hint. |

**Example:**

```csharp
csRay.setConfigFlags(
    csRay.vSyncHint |
    csRay.windowResizable |
    csRay.msaa4xHint
);

csRay.newWindow(800, 450, "Configured Window");
```

Configuration flags can be combined using the bitwise OR operator (`|`).

### 🎨 Drawing & Shapes

| Method | Description |
|---|---|
| `csRay.beginDrawing()` | Begins a drawing frame. |
| `csRay.drawBillboardPro(camera, texture, source, position, up, size, origin, rotation, tint)` | Draws a billboard with custom texture region, orientation, size, origin, and rotation. |
| `csRay.endDrawing()` | Ends a drawing frame. |
| `csRay.clearBG(color)` | Clears the background. |
| `csRay.drawPixel(x, y, color)` | Draws a pixel. |
| `csRay.drawPixelV(position, color)` | Draws a pixel using a `Vector2`. |
| `csRay.drawLine(x1, y1, x2, y2, color)` | Draws a line. |
| `csRay.drawLineV(start, end, color)` | Draws a line using vectors. |
| `csRay.drawLineEx(start, end, thickness, color)` | Draws a line with custom thickness. |
| `csRay.drawLineBezier(start, end, thickness, color)` | Draws a Bezier line. |
| `csRay.drawRect(x, y, width, height, color)` | Draws a rectangle. |
| `csRay.drawRectV(position, size, color)` | Draws a rectangle using vectors. |
| `csRay.drawRectOutline(x, y, width, height, color)` | Draws a rectangle outline. |
| `csRay.drawRectOutlineV(position, size, color, thickness)` | Draws an outlined rectangle using vectors. |
| `csRay.drawRoundRect(rect, roundness, segments, color)` | Draws a rounded rectangle. |
| `csRay.drawRoundRectOutline(rect, roundness, segments, thickness, color)` | Draws a rounded rectangle outline. |
| `csRay.drawRectGradientV(...)` | Draws a vertical gradient rectangle. |
| `csRay.drawRectGradientH(...)` | Draws a horizontal gradient rectangle. |
| `csRay.drawCircle(x, y, radius, color)` | Draws a circle. |
| `csRay.drawCircleV(position, radius, color)` | Draws a circle using a vector. |
| `csRay.drawCircleOutline(x, y, radius, color)` | Draws a circle outline. |
| `csRay.drawCircleGradient(center, radius, inner, outer)` | Draws a gradient circle. |
| `csRay.drawCircleSector(...)` | Draws a circle sector. |
| `csRay.drawCircleSectorOutline(...)` | Draws a circle sector outline. |
| `csRay.drawEllipse(center, radiusX, radiusY, color)` | Draws an ellipse. |
| `csRay.drawEllipseOutline(center, radiusX, radiusY, color)` | Draws an ellipse outline. |
| `csRay.drawTriangle(a, b, c, color)` | Draws a filled triangle. |
| `csRay.drawTriangleOutline(a, b, c, color)` | Draws a triangle outline. |
| `csRay.drawRing(...)` | Draws a ring. |
| `csRay.drawRingOutline(...)` | Draws a ring outline. |
| `csRay.drawPoly(center, sides, radius, rotation, color)` | Draws a polygon. |
| `csRay.drawPolyOutline(center, sides, radius, rotation, color)` | Draws a polygon outline. |
| `csRay.beginScissor(x, y, width, height)` | Begins scissor mode. |
| `csRay.endScissor()` | Ends scissor mode. |
| `csRay.beginBlend(mode)` | Begins blend mode. |
| `csRay.endBlend()` | Ends blend mode. |

### 🔤 Text & Fonts

| Method | Description |
|---|---|
| `csRay.drawText(text, x, y, size, color)` | Draws text. |
| `csRay.drawTextEx(font, text, position, fontSize, spacing, color)` | Draws text using a custom font. |
| `csRay.loadFont(path)` | Loads a font from a file. |
| `csRay.unloadFont(font)` | Unloads a font. |
| `csRay.measureText(text, size)` | Measures text width. |
| `csRay.measureTextEx(font, text, fontSize, spacing)` | Measures text using a custom font. |
| `csRay.drawFPS(x, y)` | Draws the FPS counter. |
| `csRay.loadFontEx(path, fontSize, codepoints, codepointCount)` | Loads a font with a custom size and optional custom character set. |

### 🎮 Input

**Keyboard**

| Method | Description |
|---|---|
| `csRay.isKeyDown(key)` | Checks whether a key is held. |
| `csRay.isKeyUp(key)` | Checks whether a key is released. |
| `csRay.isKeyPressed(key)` | Checks whether a key was pressed. |
| `csRay.isKeyReleased(key)` | Checks whether a key was released. |
| `csRay.isKeyPressedRepeat(key)` | Checks for repeated key presses. |
| `csRay.getKeyPressed()` | Gets the next pressed key code. |
| `csRay.getCharPressed()` | Gets the next pressed character code. |
| `csRay.keyName(key)` | Gets a key's name. |
| `csRay.keyNamePtr(key)` | Gets a key name pointer. |

**Keyboard Key Aliases**

CSharp_Script.Raylib provides simplified keyboard key properties so you don't have to repeatedly write `KeyboardKey.SomeKey`.

All aliases return the original `Raylib_cs.KeyboardKey` enum values and can be passed directly into keyboard input methods.

| Property | Corresponding Raylib Key |
|---|---|
| `csRay.keyNull` | `KeyboardKey.Null` |
| `csRay.keyBack` | `KeyboardKey.Back` |
| `csRay.keyTab` | `KeyboardKey.Tab` |
| `csRay.keyEnter` | `KeyboardKey.Enter` |
| `csRay.keyEscape` | `KeyboardKey.Escape` |
| `csRay.keySpace` | `KeyboardKey.Space` |
| `csRay.keyUp` / `keyDown` | Arrow keys |
| `csRay.keyLeft` / `keyRight` | Arrow keys |
| `csRay.keyInsert` / `keyDelete` | Insert and Delete |
| `csRay.keyBackspace` | Backspace |
| `csRay.keyPageUp` / `keyPageDown` | Page Up and Page Down |
| `csRay.keyHome` / `keyEnd` | Home and End |
| `csRay.keyCapsLock` | Caps Lock |
| `csRay.keyScrollLock` | Scroll Lock |
| `csRay.keyNumLock` | Num Lock |
| `csRay.keyPrintScreen` | Print Screen |
| `csRay.keyPause` | Pause |
| `csRay.keyF1` – `csRay.keyF12` | Function keys |
| `csRay.keyLeftShift` / `keyRightShift` | Shift keys |
| `csRay.keyLeftCtrl` / `keyRightCtrl` | Control keys |
| `csRay.keyLeftAlt` / `keyRightAlt` | Alt keys |
| `csRay.keyLeftSuper` / `keyRightSuper` | Super keys |
| `csRay.keyMenu` | Keyboard menu |
| `csRay.keyA` – `csRay.keyZ` | Letter keys |
| `csRay.keyZero` – `csRay.keyNine` | Number keys |
| `csRay.keyLeftBracket` | Left bracket |
| `csRay.keyRightBracket` | Right bracket |
| `csRay.keyBackslash` | Backslash |
| `csRay.keyGrave` | Grave accent |
| `csRay.keyApostrophe` | Apostrophe |
| `csRay.keyComma` | Comma |
| `csRay.keyMinus` | Minus |
| `csRay.keyPeriod` | Period |
| `csRay.keySlash` | Slash |

**Keypad Aliases**

| Property | Corresponding Raylib Key |
|---|---|
| `csRay.keypad0` – `csRay.keypad9` | Keypad number keys |
| `csRay.keypadDecimal` | Keypad decimal |
| `csRay.keypadDivide` | Keypad divide |
| `csRay.keypadMultiply` | Keypad multiply |
| `csRay.keypadSubtract` | Keypad subtract |
| `csRay.keypadAdd` | Keypad add |
| `csRay.keypadEnter` | Keypad Enter |
| `csRay.keypadEqual` | Keypad equal |

**Example:**

```csharp
if (csRay.isKeyPressed(csRay.keySpace))
{
    Console.WriteLine("Space pressed!");
}

if (csRay.isKeyDown(csRay.keyLeftCtrl))
{
    Console.WriteLine("Left Ctrl is held!");
}

if (csRay.isKeyPressed(csRay.keypadEnter))
{
    Console.WriteLine("Keypad Enter pressed!");
}
```

**Mouse**

| Method / Property | Description |
|---|---|
| `csRay.mousePos` | Gets mouse position. |
| `csRay.mouseDelta` | Gets mouse movement since the last frame. |
| `csRay.mouseWheel` | Gets vertical mouse wheel movement. |
| `csRay.mouseWheelV` | Gets mouse wheel movement as a vector. |
| `csRay.isMouseDown(button)` | Checks whether a mouse button is held. |
| `csRay.isMouseUp(button)` | Checks whether a mouse button is released. |
| `csRay.isMousePressed(button)` | Checks whether a mouse button was pressed. |
| `csRay.isMouseReleased(button)` | Checks whether a mouse button was released. |
| `csRay.isCursorOnScreen` | Checks whether the cursor is on screen. |
| `csRay.isCursorHidden` | Checks whether the cursor is hidden. |
| `csRay.setMousePos(x, y)` | Sets mouse position. |
| `csRay.setMouseOffset(x, y)` | Sets mouse offset. |
| `csRay.setMouseScale(x, y)` | Sets mouse scaling. |
| `csRay.setMouseCursor(cursor)` | Changes the mouse cursor. |
| `csRay.hideCursor()` | Hides the cursor. |
| `csRay.showCursor()` | Shows the cursor. |
| `csRay.enableCursor()` | Enables the cursor. |
| `csRay.disableCursor()` | Disables the cursor. |

**Mouse Button Aliases**

CSharp_Script.Raylib provides simplified mouse button properties that return the original `Raylib_cs.MouseButton` enum values.

| Property | Corresponding Raylib Button |
|---|---|
| `csRay.mouseLeft` | `MouseButton.Left` |
| `csRay.mouseRight` | `MouseButton.Right` |
| `csRay.mouseMiddle` | `MouseButton.Middle` |
| `csRay.mouseSide` | `MouseButton.Side` |
| `csRay.mouseExtra` | `MouseButton.Extra` |
| `csRay.mouseForward` | `MouseButton.Forward` |
| `csRay.mouseBack` | `MouseButton.Back` |

**Example:**

```csharp
if (csRay.isMousePressed(csRay.mouseLeft))
{
    Console.WriteLine("Left mouse button pressed!");
}

if (csRay.isMouseDown(csRay.mouseRight))
{
    Console.WriteLine("Right mouse button is held!");
}

if (csRay.isMouseReleased(csRay.mouseMiddle))
{
    Console.WriteLine("Middle mouse button released!");
}
```

### 🕹️ Gamepad

| Method | Description |
|---|---|
| `csRay.gamepadAvailable(gamepad)` | Checks whether a gamepad is available. |
| `csRay.gamepadName(gamepad)` | Gets the gamepad name. |
| `csRay.gamepadNamePtr(gamepad)` | Gets the gamepad name pointer. |
| `csRay.gamepadButtonDown(gamepad, button)` | Checks whether a button is held. |
| `csRay.gamepadButtonUp(gamepad, button)` | Checks whether a button is released. |
| `csRay.gamepadButtonPressed(gamepad, button)` | Checks whether a button was pressed. |
| `csRay.gamepadButtonReleased(gamepad, button)` | Checks whether a button was released. |
| `csRay.gamepadAxis(gamepad, axis)` | Gets gamepad axis movement. |
| `csRay.gamepadAxisCount(gamepad)` | Gets the number of gamepad axes. |
| `csRay.setGamepadVibration(gamepad, leftMotor, rightMotor, duration)` | Sets gamepad vibration. |

### 🖼️ Textures & Sprites

| Method | Description |
|---|---|
| `csRay.loadTexture(path)` | Loads a texture from a file. |
| `csRay.drawTexturePro(texture, source, destination, origin, rotation, tint)` | Draws a texture with a custom source region, destination rectangle, origin, rotation, and tint. |
| `csRay.loadTextureFromImage(image)` | Creates a GPU texture from an existing image. |
| `csRay.unloadTexture(texture)` | Unloads a texture and frees its GPU memory. |
| `csRay.unloadImage(image)` | Unloads an image and frees its memory. |
| `csRay.genImageColor(width, height, color)` | Generates an image filled with a solid color. |
| `csRay.updateTexture(texture, pixels)` | Updates the entire texture using pixel data. |
| `csRay.updateTextureRect(texture, rec, pixels)` | Updates a specific rectangular region of a texture using pixel data. |
| `csRay.textureWidth(texture)` | Gets texture width. |
| `csRay.textureHeight(texture)` | Gets texture height. |
| `csRay.drawTexture(texture, x, y, tint)` | Draws a texture. |
| `csRay.drawTextureV(texture, position, tint)` | Draws a texture using a vector position. |
| `csRay.drawTextureEx(texture, position, rotation, scale, tint)` | Draws a transformed texture. |
| `csRay.drawTextureRect(texture, source, position, tint)` | Draws a texture region. |
| `csRay.drawSprite(...)` | Draws a transformed sprite. |
| `csRay.drawTextureNPatch(...)` | Draws an N-patch texture. |
| `csRay.setTextureFilter(texture, filter)` | Sets texture filtering. |
| `csRay.setTextureWrap(texture, wrap)` | Sets texture wrapping. |

**Render textures**

| Method | Description |
|---|---|
| `csRay.loadRenderTexture(width, height)` | Creates a render texture. |
| `csRay.unloadRenderTexture(target)` | Unloads a render texture. |
| `csRay.beginTextureMode(target)` | Begins rendering to a texture. |
| `csRay.endTextureMode()` | Ends texture rendering. |

### 🖼️ CPU Images

Images can be loaded, generated, inspected, and modified before being uploaded to the GPU as textures.

| Method | Description |
|---|---|
| `csRay.loadImage(path)` | Loads an image from a file into CPU memory. |
| `csRay.unloadImage(image)` | Unloads an image and frees its memory. |
| `csRay.genImageColor(width, height, color)` | Generates an image filled with a solid color. |
| `csRay.genImageGradientLinear(width, height, direction, start, end)` | Generates an image with a linear color gradient in the specified direction. |
| `csRay.genImageGradientRadial(width, height, density, inner, outer)` | Generates an image with a radial color gradient. |
| `csRay.genImageGradientSquare(width, height, density, inner, outer)` | Generates an image with a square gradient. |
| `csRay.genImageChecked(width, height, checksX, checksY, color1, color2)` | Generates a checkerboard image using two colors. |
| `csRay.genImageWhiteNoise(width, height, factor)` | Generates an image containing white noise. |
| `csRay.genImagePerlinNoise(width, height, offsetX, offsetY, scale)` | Generates an image containing Perlin noise. |
| `csRay.genImageCellular(width, height, tileSize)` | Generates a cellular pattern image. |
| `csRay.imageWidth(image)` | Gets image width. |
| `csRay.imageHeight(image)` | Gets image height. |
| `csRay.imageFormat(image)` | Gets the image pixel format. |
| `csRay.loadImageAnim(path, ref frames)` | Loads an animated image and retrieves its frame count. |
| `csRay.loadImageAnimPtr(path, ref frames)` | Loads an animated image and returns an `IntPtr` to an allocated `Image` struct. |
| `csRay.loadImageRaw(path, width, height, format, headerSize)` | Loads raw image data from a file using the specified dimensions, pixel format, and header size. |
| `csRay.imageCopy(image)` | Creates a copy of an existing CPU image. |
| `csRay.imageFromImage(image, area)` | Creates a new image from a specified rectangular region of another image. |
| `csRay.isImageValid(image)` | Checks whether an image is valid. |
| `csRay.exportImage(image, path)` | Exports an image to a file. |

| `csRay.imageResize(ref image, width, height)` | Resizes an image using standard image resizing. |
| `csRay.imageResizeNN(ref image, width, height)` | Resizes an image using nearest-neighbor interpolation. |
| `csRay.imageCrop(ref image, area)` | Crops an image to a specified rectangular area. |
| `csRay.imageFlipHorizontal(ref image)` | Flips an image horizontally. |
| `csRay.imageFlipVertical(ref image)` | Flips an image vertically. |
| `csRay.imageRotate(ref image, degrees)` | Rotates an image by the specified number of degrees. |
| `csRay.imageRotateCW(ref image)` | Rotates an image 90 degrees clockwise. |
| `csRay.imageRotateCCW(ref image)` | Rotates an image 90 degrees counterclockwise. |
| `csRay.imageColorInvert(ref image)` | Inverts the colors of an image. |
| `csRay.imageColorGrayscale(ref image)` | Converts an image to grayscale. |
| `csRay.imageColorTint(ref image, tint)` | Applies a color tint to an image. |
| `csRay.imageColorBrightness(ref image, brightness)` | Adjusts image brightness. |
| `csRay.imageColorContrast(ref image, contrast)` | Adjusts image contrast. |
| `csRay.imageColorReplace(ref image, original, replacement)` | Replaces a specified color with another color. |
| `csRay.imageBlurGaussian(ref image, size)` | Applies Gaussian blur to an image. |
| `csRay.imageClear(ref image, color)` | Clears an image using the specified background color. |
| `csRay.imageDrawPixel(ref image, x, y, color)` | Draws a pixel directly onto a CPU image. |
| `csRay.imageDrawLine(ref image, x1, y1, x2, y2, color)` | Draws a line directly onto a CPU image. |
| `csRay.imageDrawRect(ref image, area, color)` | Draws a filled rectangle onto a CPU image. |
| `csRay.imageDrawCircle(ref image, x, y, radius, color)` | Draws a filled circle onto a CPU image. |
| `csRay.imageDraw(ref destination, source, sourceArea, destinationArea, tint)` | Draws one CPU image onto another using specified source and destination regions and a tint. |
| `csRay.imagePixel(image, x, y)` | Gets the color of a specific pixel in an image. |

### 🔊 Audio

**Sound effects**

| Method | Description |
|---|---|
| `csRay.initAudio()` | Initializes the audio device. |
| `csRay.closeAudio()` | Closes the audio device. |
| `csRay.isAudioReady` | Checks whether audio is initialized. |
| `csRay.loadSound(path)` | Loads a sound. |
| `csRay.unloadSound(sound)` | Unloads a sound. |
| `csRay.playSound(sound)` | Plays a sound. |
| `csRay.pauseSound(sound)` | Pauses a sound. |
| `csRay.resumeSound(sound)` | Resumes a sound. |
| `csRay.stopSound(sound)` | Stops a sound. |
| `csRay.isSoundPlaying(sound)` | Checks whether a sound is playing. |
| `csRay.setVolume(sound, volume)` | Sets sound volume. |
| `csRay.setSoundPitch(sound, pitch)` | Changes sound pitch. |
| `csRay.setSoundPan(sound, pan)` | Changes sound panning. |

**Music streams**

| Method | Description |
|---|---|
| `csRay.loadMusic(path)` | Loads a music stream. |
| `csRay.unloadMusic(music)` | Unloads a music stream. |
| `csRay.playMusic(music)` | Starts music playback. |
| `csRay.pauseMusic(music)` | Pauses music playback. |
| `csRay.resumeMusic(music)` | Resumes music playback. |
| `csRay.stopMusic(music)` | Stops music playback. |
| `csRay.updateMusic(music)` | Updates a music stream. |
| `csRay.isMusicPlaying(music)` | Checks whether music is playing. |
| `csRay.setVolume(music, volume)` | Sets music volume. |
| `csRay.setMusicPitch(music, pitch)` | Changes music pitch. |
| `csRay.setMusicPan(music, pan)` | Changes music panning. |
| `csRay.seekMusic(music, seconds)` | Changes music playback position. |
| `csRay.musicTimePlayed(music)` | Gets elapsed playback time. |
| `csRay.musicTimeLength(music)` | Gets total music duration. |

**Audio Streams**

Audio streams allow you to play and control audio data directly.

| Method | Description |
|---|---|
| `csRay.loadAudioStream(sampleRate, sampleSize, channels)` | Creates an audio stream with the specified sample rate, sample size, and channel count. |
| `csRay.isAudioStreamValid(stream)` | Checks whether an audio stream is valid. |
| `csRay.unloadAudioStream(stream)` | Unloads an audio stream. |
| `csRay.playAudioStream(stream)` | Starts audio stream playback. |
| `csRay.pauseAudioStream(stream)` | Pauses audio stream playback. |
| `csRay.resumeAudioStream(stream)` | Resumes audio stream playback. |
| `csRay.stopAudioStream(stream)` | Stops audio stream playback. |
| `csRay.isAudioStreamPlaying(stream)` | Checks whether an audio stream is playing. |
| `csRay.isAudioStreamProcessed(stream)` | Checks whether an audio stream buffer has been processed and is ready for new data. |
| `csRay.setAudioStreamVolume(stream, volume)` | Sets audio stream volume. |
| `csRay.setAudioStreamPitch(stream, pitch)` | Changes audio stream pitch. |
| `csRay.setAudioStreamPan(stream, pan)` | Changes audio stream panning. |
| `csRay.setAudioStreamBufferSizeDefault(size)` | Sets the default audio stream buffer size. |
| `csRay.updateAudioStream(stream, data, frameCount)` | Updates an audio stream with new audio data. |

### 📷 Cameras

**2D Camera**

| Method | Description |
|---|---|
| `csRay.camera2D(offset, target, rotation, zoom)` | Creates a 2D camera. |
| `csRay.setCameraTarget(ref camera, target)` | Changes camera target. |
| `csRay.setCameraOffset(ref camera, offset)` | Changes camera offset. |
| `csRay.setCameraZoom(ref camera, zoom)` | Changes camera zoom. |
| `csRay.setCameraRotation(ref camera, rotation)` | Changes camera rotation. |
| `csRay.beginCamera2D(camera)` | Begins 2D camera mode. |
| `csRay.endCamera2D()` | Ends 2D camera mode. |
| `csRay.screenToWorld(position, camera)` | Converts screen coordinates to world coordinates. |
| `csRay.worldToScreen(position, camera)` | Converts world coordinates to screen coordinates. |


**3D Camera**

| Method | Description |
|---|---|
| `csRay.camera3D(position, target, up, fovY, projection)` | Creates a 3D camera. |
| `csRay.setCameraPos(ref camera, position)` | Changes camera position. |
| `csRay.setCameraTarget(ref camera, target)` | Changes camera target. |
| `csRay.setCameraUp(ref camera, up)` | Changes camera up vector. |
| `csRay.setCameraFov(ref camera, fov)` | Changes vertical field of view. |
| `csRay.beginCamera3D(camera)` | Begins 3D camera mode. |
| `csRay.endCamera3D()` | Ends 3D camera mode. |
| `csRay.screenToWorldRay(position, camera)` | Creates a world-space ray from screen coordinates. |
| `csRay.updateCamera(ref camera, mode)` | Updates a 3D camera using a built-in camera control mode. |
| `csRay.updateCameraPro(ref camera, movement, rotation, zoom)` | Updates a 3D camera using custom movement, rotation, and zoom values. |   
| `csRay.cameraForward(ref camera)` | Gets the camera's forward direction vector. |
| `csRay.cameraUp(ref camera)` | Gets the camera's up direction vector. |
| `csRay.cameraRight(ref camera)` | Gets the camera's right direction vector. |
| `csRay.cameraMoveForward(ref camera, distance, worldPlane)` | Moves the camera forward by the specified distance. |
| `csRay.cameraMoveRight(ref camera, distance, worldPlane)` | Moves the camera right by the specified distance. |
| `csRay.cameraMoveUp(ref camera, distance)` | Moves the camera upward by the specified distance. |
| `csRay.cameraMoveToTarget(ref camera, delta)` | Moves the camera closer to or farther from its target. |
| `csRay.cameraYaw(ref camera, angle, aroundTarget)` | Rotates the camera horizontally around its vertical axis. |
| `csRay.cameraPitch(ref camera, angle, lockView, aroundTarget, rotateUp)` | Rotates the camera vertically with configurable view locking and target behavior. |
| `csRay.cameraRoll(ref camera, angle)` | Rotates the camera around its forward axis. |

### 🔺 3D Mesh Generation

| Method | Description |
|---|---|
| `csRay.genMeshCube(width, height, length)` | Generates a cube mesh. |
| `csRay.genMeshSphere(radius, rings, slices)` | Generates a sphere mesh. |
| `csRay.genMeshPlane(width, length, resX, resZ)` | Generates a plane mesh with configurable resolution. |
| `csRay.genMeshCylinder(radius, height, slices)` | Generates a cylinder mesh. |
| `csRay.genMeshTorus(radius, size, radSeg, sides)` | Generates a torus mesh. |
| `csRay.genMeshKnot(radius, size, radSeg, sides)` | Generates a knot mesh. |
| `csRay.unloadMesh(mesh)` | Unloads a mesh and frees its resources. |

### 🎭 3D Materials

| Method | Description |
|---|---|
| `csRay.loadMaterialDefault()` | Loads the default Raylib material. |
| `csRay.unloadMaterial(material)` | Unloads a material and frees its resources. |
| `csRay.drawMesh(mesh, material, transform)` | Draws a mesh using the specified material and transformation matrix. |

### 💥 Collision Detection & Raycasting

**2D**

| Method | Description |
|---|---|
| `csRay.collides(point, center, radius)` | Point vs. circle. |
| `csRay.collides(point, p1, p2, p3)` | Point vs. triangle. |
| `csRay.collides(start1, end1, start2, end2, ref collisionPoint)` | Line vs. line. |
| `csRay.collides(center, radius, rect)` | Circle vs. rectangle. |
| `csRay.collides(a, b)` | Rectangle vs. rectangle. |
| `csRay.collides(point, rect)` | Point vs. rectangle. |
| `csRay.collides(a, radiusA, b, radiusB)` | Circle vs. circle. |

**3D**

| Method | Description |
|---|---|
| `csRay.collides(a, b)` | Bounding box vs. bounding box. |
| `csRay.collides(box, center, radius)` | Bounding box vs. sphere. |
| `csRay.collides(centerA, radiusA, centerB, radiusB)` | Sphere vs. sphere. |
| `csRay.rayHits(ray, box)` | Ray vs. bounding box. |
| `csRay.rayHits(ray, center, radius)` | Ray vs. sphere. |
| `csRay.rayHits(ray, mesh, transform)` | Ray vs. mesh. |

### 🧊 3D Shapes & Drawing

| Method | Description |
|---|---|
| `csRay.drawCube(position, size, color)` | Draws a cube. |
| `csRay.drawCubeWires(position, size, color)` | Draws cube wireframes. |
| `csRay.drawSphere(center, radius, color)` | Draws a sphere. |
| `csRay.drawSphereEx(center, radius, rings, slices, color)` | Draws a configurable sphere. |
| `csRay.drawSphereWires(center, radius, rings, slices, color)` | Draws sphere wireframes. |
| `csRay.drawCylinder(position, radiusTop, radiusBottom, height, slices, color)` | Draws a cylinder. |
| `csRay.drawCylinderEx(start, end, startRadius, endRadius, sides, color)` | Draws a custom cylinder between two points. |
| `csRay.drawCylinderWires(...)` | Draws cylinder wireframes. |
| `csRay.drawCylinderWiresEx(...)` | Draws custom cylinder wireframes. |
| `csRay.drawPlane(center, size, color)` | Draws a plane. |
| `csRay.drawGrid(slices, spacing)` | Draws a 3D grid. |
| `csRay.drawLine3D(start, end, color)` | Draws a 3D line. |
| `csRay.drawPoint3D(position, color)` | Draws a 3D point. |
| `csRay.drawCircle3D(...)` | Draws a 3D circle. |
| `csRay.drawCapsule(start, end, radius, slices, rings, color)` | Draws a capsule. |
| `csRay.drawCapsuleWires(...)` | Draws capsule wireframes. |
| `csRay.drawRay(ray, color)` | Draws a ray. |
| `csRay.drawBillboard(camera, texture, position, scale, tint)` | Draws a camera-facing billboard. |
| `csRay.drawBillboardRect(...)` | Draws a billboard using a texture region. |
| `csRay.drawBounds(box, color)` | Draws a bounding box. |

### 🧱 3D Models

| Method | Description |
|---|---|
| `csRay.loadModel(path)` | Loads a 3D model. |
| `csRay.unloadModel(model)` | Unloads a model. |
| `csRay.drawModel(model, position, scale, tint)` | Draws a model. |
| `csRay.drawModelEx(model, position, rotationAxis, rotationAngle, scale, tint)` | Draws a transformed model. |
| `csRay.drawModelWires(model, position, scale, tint)` | Draws model wireframes. |
| `csRay.modelBounds(model)` | Gets a model's bounding box. |

### ✨ Shaders

Shaders allow you to customize how objects and textures are rendered using GPU programs.

| Method | Description |
|---|---|
| `csRay.loadShader(vertexPath, fragmentPath)` | Loads a shader from vertex and fragment shader files. |
| `csRay.loadShaderFromMemory(vertexCode, fragmentCode)` | Loads a shader from shader source code in memory. |
| `csRay.unloadShader(shader)` | Unloads a shader. |
| `csRay.beginShader(shader)` | Begins drawing with a shader. |
| `csRay.endShader()` | Ends shader drawing mode. |
| `csRay.getShaderLocation(shader, name)` | Gets the location of a shader uniform. |
| `csRay.setShaderTexture(shader, location, texture)` | Sets a texture uniform for a shader. |
| `csRay.loadShader(fragmentPath)` | Loads a shader from a fragment shader file using the default vertex shader. |
| `csRay.shaderAttributeLocation(shader, name)` | Gets the location of a shader attribute by name. |
| `csRay.setShaderFloat(shader, location, value)` | Sets a float uniform value in a shader. |
| `csRay.setShaderInt(shader, location, value)` | Sets an integer uniform value in a shader. |
| `csRay.setShaderVector2(shader, location, value)` | Sets a Vector2 uniform value in a shader. |
| `csRay.setShaderVector3(shader, location, value)` | Sets a Vector3 uniform value in a shader. |
| `csRay.setShaderVector4(shader, location, value)` | Sets a Vector4 uniform value in a shader. |
| `csRay.setShaderColor(shader, location, value)` | Sets a color uniform value in a shader. |

**Example:**

```csharp
Shader shader = csRay.loadShader(
    "shaders/basic.vs",
    "shaders/basic.fs"
);

int colorLocation = csRay.getShaderLocation(shader, "tint");

// Inside your drawing loop:
csRay.beginShader(shader);

csRay.drawCircle(400, 225, 80, csRay.white);

csRay.endShader();

// When finished:
csRay.unloadShader(shader);

### 📸 Screenshots & Screen Capture

| Method | Description |
|---|---|
| `csRay.takeScreenshot(path)` | Saves a screenshot of the current window to a file. |
| `csRay.captureScreen()` | Captures the current screen and returns it as a CPU Image. |
| `csRay.captureTexture(texture)` | Captures a GPU texture and returns it as a CPU Image. |

### ⏱️ Timing

| Property | Description |
|---|---|
| `csRay.deltaTime` | Gets frame time in seconds. |
| `csRay.fps` | Gets the current FPS. |

### 🎨 Colors

The following built-in colors are available:

| Property | Color |
|---|---|
| `csRay.black` | Black |
| `csRay.white` | White |
| `csRay.red` | Red |
| `csRay.green` | Green |
| `csRay.blue` | Blue |
| `csRay.yellow` | Yellow |
| `csRay.orange` | Orange |
| `csRay.purple` | Purple |
| `csRay.pink` | Pink |
| `csRay.gray` | Gray |
| `csRay.darkGray` | Dark gray |
| `csRay.lightGray` | Light gray |
| `csRay.brown` | Brown |
| `csRay.gold` | Gold |
| `csRay.transparent` | Transparent |

These properties return Raylib `Color` values and can be used directly in drawing methods.

### 🎞️ 2D Animation

CSharp_Script.Raylib includes a custom `Animation2D` struct for managing frame-based 2D sprite animations.

| Member | Description |
|---|---|
| `Animation2D(frames, frameTime, loop)` | Creates an animation using an array of source rectangles, a frame duration, and an optional looping setting. |
| `Frames` | Gets or sets the animation's source rectangle frames. |
| `FrameTime` | Gets or sets the duration of each animation frame in seconds. |
| `Timer` | Tracks elapsed time for the current animation frame. |
| `CurrentFrame` | Gets or sets the current animation frame index. |
| `Loop` | Determines whether the animation repeats after reaching its final frame. |
| `Finished` | Indicates whether a non-looping animation has finished. |
| `Update(delta)` | Updates animation timing and advances frames using the supplied delta time. |
| `Current` | Gets the source rectangle of the current animation frame. |

**Example:**

```csharp
Texture2D texture = loadTexture("player.png");

Rectangle[] frames =
{
    rect(0, 0, 32, 32),
    rect(32, 0, 32, 32),
    rect(64, 0, 32, 32),
    rect(96, 0, 32, 32)
};

Animation2D animation = new Animation2D(frames, 0.12f);

while (!shouldClose)
{
    animation.Update(deltaTime);

    beginDrawing();
    clearBG(black);

    drawTextureRect(
        texture,
        animation.Current,
        vec2(200, 200),
        white
    );

    endDrawing();
}

unloadTexture(texture);

## ⚠️ Notes & Behavior

- CSharp_Script.Raylib is a wrapper around Raylib-cs, not a replacement for Raylib itself.
- Most methods directly call the corresponding Raylib-cs API.
- You must initialize a window using `newWindow()` before performing normal drawing operations.
- Drawing commands must be placed between `beginDrawing()` and `endDrawing()`.
- Use `beginCamera2D()` / `endCamera2D()` and `beginCamera3D()` / `endCamera3D()` when working with cameras.
- Initialize audio using `initAudio()` before loading or playing audio.
- Music streams should be updated regularly using `updateMusic()` during playback.
- Loaded resources such as textures, fonts, sounds, music, render textures, and models should be unloaded when no longer needed.
- Raylib resources generally require a valid initialized context and should be managed according to Raylib's lifetime requirements.
- Keyboard, mouse, and gamepad input methods return the state reported by Raylib.
- `deltaTime` returns frame time in seconds, not milliseconds.
- `monitorNamePtr()` and `keyNamePtr()` expose native pointers. Use caution when working with unmanaged memory.
- Methods generally follow the behavior and exception handling of their underlying Raylib-cs APIs.
- The library requires compatible Raylib-cs dependencies and native Raylib binaries.
- `clipboardTextPtr` exposes a native pointer. Prefer `clipboardText` when you only need the clipboard contents as a managed string.
- Dropped-file paths should be retrieved while the dropped-file data is valid.
- Screenshots are saved to the path provided to `takeScreenshot()`.
- Shaders are GPU resources and should be unloaded using `unloadShader()` when no longer needed.
- Shader uniforms must use the correct data type expected by the shader.
- Shader files must be accessible from the application's working directory when loaded using file paths.
- `loadImageAnim()` returns an `Image` containing the animated image data. The `frames` argument receives the number of animation frames.
- `loadImageAnimPtr()` allocates unmanaged memory for the returned `Image` struct. The caller must release that struct memory using `Marshal.FreeHGlobal()`. The image's pixel data must also be unloaded separately using `unloadImage()`.
- `Animation2D` is a custom animation utility included in the framework. Its `Update()` method should be called regularly, usually once per frame.
- `Animation2D.FrameTime` represents the duration of each frame in seconds.
- `Animation2D.Current` returns the source rectangle for the current animation frame.
- CPU image editing methods generally modify the supplied `Image` through a `ref` parameter.
- GPU texture methods operate on `Texture2D` resources, while CPU image methods operate on `Image` resources.
- `captureScreen()` captures the current screen into a CPU image and should be called after drawing has been completed.
- `captureTexture()` converts a GPU texture into a CPU image.
- Audio stream updates should provide valid audio sample data and the appropriate frame count.
- `updateAudioStream()` uses an unsafe pointer to audio data and requires an unsafe context when called from C#.
- `drawMesh()` requires a valid mesh, material, and transformation matrix.
- Meshes and materials should be unloaded when they are no longer needed.
- `shaderLocation()` retrieves uniform locations, while `shaderAttributeLocation()` retrieves vertex attribute locations.
- Typed shader methods such as `setShaderFloat()`, `setShaderVector3()`, and `setShaderColor()` simplify setting individual shader uniforms.

## 📄 License

**CSharp_Script.Raylib Attribution License (Custom License)**

CSharp_Script.Raylib is licensed under the custom CSharp_Script.Raylib Attribution License.

You are free to:

- Use the library in personal, open-source, and commercial projects.
- Modify and adapt the source code.
- Redistribute original or modified versions.
- Sell copies or incorporate the library into commercial software.

**Attribution is required.** You must clearly credit:

**IT4 (@it4a) — Original Creator of CSharp_Script.Raylib**

Attribution must be visible to end users, such as in your project's README, credits screen, About page, or documentation.

This requirement also applies to modified and redistributed versions.

See the [`LICENSE`](LICENSE) file for the complete license terms.

**Note:** Raylib-cs and Raylib are separate third-party projects and remain subject to their own respective licenses.

## find IT4 online hehe

- YouTube: https://www.youtube.com/@it4a

### If you want to suggest new features, bug fixes etc, here is the unlisted youtube link where you can suggest features, where then i'll read your suggestions, and then i'll try my best to add them: 
-The link: https://www.youtube.com/shorts/9xqnMRSpwVA
---

**CSharp_Script.Raylib — Less boilerplate. More games.**
