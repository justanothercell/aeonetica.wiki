# Renderer

Aeonetica features an OpenGL-based 2D general purpose renderer as the main part of the client application.

## Index

1. Basic Usage
2. Textures
3. Shaders
4. Material Systemngs
5. Custom Render Pipeline
6. Advanced Features
7. Internal Workings

## 1. Basic Usage

### 1.1 Layers 

In the center of the whole rendering process stands the `Renderer` object. You can acquire an instance by implementing a `Layer`.
`Layer`s hold all data about the rendering process. They also handle window events and are responsible to decide which `ClientHandles` get drawn.

A basic layer implementation may look like this:

```rust
// mods/mymod/src/client.rs
use aeonetica_client::renderer::{Renderer, Layer};
use aeoneitca_engine::math::camrea::Camera;

struct MyLayer {
    
}

impl Layer for MyLayer {
    fn instanciate_camera(&self) -> Camera {
        // create a Camera instance
        // Example: give this camera a field of view of 48 horizontal and 27 vertical (16:9 aspect ratio)
        // and align the coordinate center to the center of the screen
        Camera::new(-24.0, 24.0, -13.5, 13.5, -1.0, 1.0)
    }
}
```

Optionally, you can implement the following functions to access more functionality:

```rust
// in mods/mymod/src/client.rs
// ...

impl Layer for MyLayer {
    // ...

    // run once on layer creation, initialize you rendering data and settings here. 
    fn attach(&mut self, renderer: &mut Renderer) {}

    // run once on client exit
    fn quit(&mut self, renderer: &mut Renderer) {}

    // run once every frame before rendering to update the camera position, roatation or FOV
    fn update_camera(&mut self, store: &mut DataStore, camera: &mut Camera, delta_time: f64) {}

    // run once every frame before ClientHandles receive their render call
    fn pre_handles_update(&mut self, store: &mut DataStore, renderer: &mut Renderer, delta_time: f64) {}

    // run once every frame after ClientHandles have received their render call
    fn post_handles_update(&mut self, store: &mut DataStore, renderer: &mut Renderer, delta_time: f64) {}

    // run on window event; return if the event was processed
    fn event(&mut self, event: &Event) -> bool { false|true }

    // set activeness of the layer, if the return value is false, the layer will no longer receive event and update calls
    fn active(&self) -> bool { true|false }

    // set the name of the layer, this is especially useful for debugging
    fn name(&self) -> &'static str { "MyLayer" }

    // check if the layer is marked as an overlay (UI layer)
    fn is_overlay(&self) -> bool { true|false }
}
```

### 1.2 Events

Window events are processed in the `Layer`s `event()` function. The following events exist:

```rust
KeyPressed(KeyCode)             // emitted on keyboard key press, `KeyCode` denotes the pressed key.
KeyReleased(KeyCode)            // emitted on keyboard key release, `KeyCode` denotes the released key.
MouseButtonPressed(MouseButton) // emitted on mouse button press
MouseButtonRelease(MouseButton) // emitted on mouse button release
MouseScrolled(Vector2<f32>)     // emitted on mouse scrolling, value denotes the amount that was scrolled, vertical and horizontal
MouseMoved(Vector2<f32>)        // emitted on mouse movement, value denotes the position of the mouse pointer relative to the window
WindowClose()                   // emitted on window close
WindowResize(Vector2<i32>)      // emitted on window resiye, value denotes the new window size in pixels
```

> **Note**
> If an event was handled, return `true` from the `event()` function to mark the event as handled. This way it will
not be processed further by other `Layer`s.

### 1.3 Renderable Objects

The easiest way of using the Aeonetica rendering system is via the so-called `Renderable` objects. The following objects are built-in by default:

```rust
Quad // draw quads and rectangles either with a flat color, a texture or a sprite.
Line // draw simple flat-colored lines
TextArea // draw simple, flat-colored strings of text
ParticleEmitter // basic particle system implementation, *WIP*
```

The `Renderer` interacts with `Renderable`s using the following four functions:
```rust
// client/src/renderer/mod.rs, in impl Renderer
fn add(renderer: &mut Renderer, item: &mut impl Renderable); // add an item to the render buffers
fn modify(renderer: &mut Renderer, item: &mut impl Renderable) -> ErrorResult<()>; // apply modifications of an item to the render buffers
fn draw(renderer: &mut Renderer, item: &mut impl Renderable) -> ErrorResult<()>; // add or modify an item as needed
fn remove(renderer: &mut Renderer, item: &mut impl Renderable); // remove an item from the render buffers
```

*Example: creating a simple line and adding it to the renderer:*

```rust
// mods/mymod/src/client.rs, in impl Layer for MyLayer, function attach()
// arguments: start position, end position, weight, z_index, color
// returns: Line
let mut line = Line::new(Vector2::new(0.0, 0.0), Vector2::new(20.0, 10.0), 0.1, 2, [1.0, 0.0, 1.0, 1.0]);
renderer.add(&mut line);
```

> **Note**
> Creating custom `Renderable` implementations is supported. See more in 5. Advanced Features

## 2. Textures

In the renderer, `Texture`s are used to display images and text. In combination with a material supporting textures, they can be attached to most `Renderable` items.
(e.g.: Creating a textured quad can be done using the type `Quad<FlatTexture>` with the `with_texture` or `with_sprite` constructor function.) 

### 2.1 Basic Textures

In general, textures are represented using the `Texture` struct. Most renderer functions however will accept only the ID of the texture in the `RenderID` type.
Use `Texture::id()` to receive this id.

Textures can be loaded from images either directly from a file:
```rust
fn from_file(image_path: &str) -> ErrorResult<Texture>;
// Example usage:
let texture = Texture::from_file("/your/image/path").expect("error loading image");
```
Or from a inline stream of bytes, best used in conjunction with `include_bytes!()`:
```rust
fn from_bytes(bytes: &[u8]) -> ErrorResult<Texture>;
// Example usage:
let texture = Texture::from_bytes(include_bytes!("your/image/path")).expect("error loading image");
```

> **Note**
> For loading images, the only supported formats currently are `rgba8` (32 bits) or `rgb8` (24 bits).

Optionally, you can also create an empty texture:
```rust
fn create(size: Vector2<u32>, format: Format) -> Texture;
// Example usage:
let empty_texture = Texture::create(Vector2::new(64, 64), Format::RgbaU8);
```
In this function, `format` denotes the data type of the pixels. Supported data types are:

- `RgbaU8` 32 bits, transparency, 4 channels, 8 bits per channel
- `RgbU8` 24 bits, no transparency, 3 channels, 8 bits per channel
- `RgbF16` 64 bits, transparency, 4 channels, 16 bits per channel

Writing data to a texture works via the `Texture::set_data()` method:
```rust
fn set_data(&Texture, data: &[u8]);
// example usage:
let texture = ...; // create texture here
let data = ...; // create image data here
let bytes = data.as_bytes(); // convert data to bytes (might be different depending on data type)
texture.set_data(bytes);
```

> **Note**
> Textures may also be used as a render target. See under `FrameBuffer` in `5. Custom render Pipeline`

### 2.2 Spritesheets

Since switching between many textures during rendering is slow, most games use so-called sprite-sheets to combine many sprites into a single big texture.
By ordering all sprites in a fixed grid, you can access each one individually using the `SpriteSheet` wrapper around a simple `Texture`.

A correct sprite-sheet may look like this:
![sprite sheet](./assets/sprite-sheet.png)

To create a `SpriteSheet` from a texture use:
```rust
fn from_texture(texture: Texture, sprite_size: Vector2<u32>) -> ErrorResult<SpriteSheet>;
// example usage
let texture = ...; // load texture here
let sprite_sheet = SpriteSheet::from_texture(texture, Vector2::new(16, 16)).expect("error creating sprite-sheet from texture");
```

The sprites now get indexed on the texture from left to right and up to down and can be retrieved using `get()`:
```rust
fn get(&SpriteSheet, index: u32) -> Option<Sprite>;
// example usage
let sprite_sheet = ...; // create sprite-sheet here
let sprite = sprite_sheet.get(0 /*any valid sprite index*/).expect("error retrieving sprite 0");
```

Here, the successful return value is of type `Sprite`. This struct contains all important information for the renderer to know where and on which texture the sprite is located.
To, for example, create a `Quad` using a sprite, use the `with_sprite` funcion:
```rust
fn with_sprite(position: Vector2<f32>, size: Vector2<f32>, z_index: u8, sprite: Sprite) -> Quad<FlatTexture>;
// example usage
let sprite = ...; // create sprite here
let quad = Quad::with_sprite(Vector2::new(0.0, 0.0), Vector2::new(1.0, 1.0), 0, sprite);
```

### 2.3 Bitmap Fonts

Working similar to sprite-sheets, aeonetica comes with a basic font renderer based on bitmap textures.

> **Note**
> When referring to `bitmap`, we currently mean monochrome textures, as they still use the `RgbaU8` layout right now. (subject to change)

For drawing text, you first need to load a font. Aeonetica fonts consist of two parts: The font texture and character lookup table.
The character lookup table can either be a `.ron` (here renamed to `.bmf`) file or a simple `Hashmap<char, u32>`.

**Example font texture:**

![font texture](./assets/font-texture.png)

**Example font character lookup:** (`.bmf`/`.ron` file)

```rust
// font.bmf
(
    texture: "<your font>.png",
    monospaced: false, // set to true if monospaced
    char_size: (5, 10), // monospaced character size, comparable to the sprite size
    characters: { // character lookup (ascii char and sprite index on the texture)
        "A":  0, "B":  1, "C":  2, "D":  3, "E":  4, "F":  5, "G":  6, "H":  7, "I":  8, "J":  9,
        "K": 10, "L": 11, "M": 12, "N": 13, "O": 14, "P": 15, "Q": 16, "R": 17, "S": 18, "T": 19,
        "U": 20, "V": 21, "W": 22, "X": 23, "Y": 24, "Z": 25,

        "a": 40, "b": 41, "c": 42, "d": 43, "e": 44, "f": 45, "g": 46, "h": 47, "i": 48, "j": 49,
        "k": 50, "l": 51, "m": 52, "n": 53, "o": 54, "p": 55, "q": 56, "r": 57, "s": 58, "t": 59,
        "u": 60, "v": 61, "w": 62, "x": 63, "y": 64, "z": 65,

        "0": 80, "1": 81, "2": 82, "3": 83, "4": 84, "5": 85, "6": 86, "7": 87, "8": 88, "9": 89,

        "(": 100, ")": 101, "[": 102, "]": 103, "{": 104, "}": 105, "#": 106, "'": 107, "`": 108, "´": 109,
       "\"": 110, "°": 111, "^": 112, "|": 113, ".": 114, ",": 115, ":": 116, ";": 117, "!": 118, "?": 119,
        "/": 120,"\\": 121, "*": 122, "+": 123, "-": 124, "<": 125, ">": 126, "~": 127, "@": 128, "&": 129,

        " ": 160
    }
)
```

To now create a font from these files, use `BitmapFont::from_texture_and_fontdata()`:
```rust
fn from_texture_and_fontdata(texture: Texture, fontdata: &str) -> ErrorResult<BitmapFont>;
// example usage:
let font_texture = ...; // load font texture here
let font = BitmapFont::from_texture_and_fontdata(font_texture, include_str!("/path/to/font.bmf")).expect("error generating bitmap font");
```

Drawing text is made easy via the `TextArea` `Renderable` implementation:
```rust
fn with_string<S: Into<String>>(position: Vector2<f32>, z_index: u8, font_size: f32, spacing: f32, font: Rc<BitmapFont>, material: Rc<FlatTexture>, string: S) -> TextArea<_, _>;
// example usage:
let font = Rc::new(...); // load font here
// generics allocate the buffer space for the renderer:
//   - first is the number of vertices, have to be exactly 4x the number of chars (compile-time checked)
//   - second is the number of characters
let mut text_area = TextArea::<48, 12>::with_string(Vector2::new(0.0, 0.0), 0, 10.0, 2.0, font, FlatTexture::get(), "Hello, World");
// adding the text_area to the renderer
let renderer = &mut ...; // retrieve renderer from somewhere
renderer.add(&mut text_area);
```

> **Note**
> If the string is shorter than the allocated space, the rest will get filled with spaces. Make sure your texture provides a `' '` character!

## 3. Shaders

## 4. Material System

## 5. Custom Render Pipeline

## 6. Advanced Features

## 7. Internal Workings

