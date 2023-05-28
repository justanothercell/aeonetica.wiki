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

#### 1.1 Layers 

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

## 3. Shaders

## 4. Material System

## 5. Custom Render Pipeline

## 6. Advanced Features

## 7. Internal Workings

