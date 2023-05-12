To interact with the clients, an `Entity` can create a `ClientHandle`, which is a client side correspondent of this entity. 
The entity and handle can call functions remotely on the other side by using the `Messenger` Module server side and a `ClientMessenger` client side.

<h6>This tutorial extends on the previous ones. It requires a server and client mod environment with `MyModule` being implemented for the server and be added to an entity on startup.</h6>

# 1 - Create ClientHandle
`client.rs`
Create a crate-wide visible `ClientHandle` and implement `ClientEntity` (a dummy trait for type safity) and `ClientHandle` (for the actual logic).

You can ignore the required implementation of `fn owning_layer(&self) -> TypeId` for now and fill the type argument with a dummy value, here `()`.

```rs
pub(crate) struct MyClientHandle {}

impl ClientEntity for MyClientHandle {}

impl ClientHandle for MyClientHandle {
    fn owning_layer(&self) -> TypeId {
        type_to_id::<()>()
    }
}
´``
# 2 - Set up remote function calls
Now you can implement the functions that you want to call remotely.<br>
`server.rs`
```rs
// create the function that we want to call from client side inside the server module
impl MyModule {
    pub(crate) fn receive_client_msg(_id: &Id, _engine: &mut Engine, msg: String){
        log!("received client msg: {msg}")
    }
}
```
`client.rs`
```rs
// create the function that we want to call from server side inside the client module
impl MyClientHandle {
    pub(crate) fn receive_server_msg(&mut self, msg: String){
        log!("received server msg: {msg}")
    }
}
```
# 3 - Set up communication
The server/client remote function calling will now be explained and then used during step 3.<br>
There are two message send modes:
- `SendMode::Safe` - uses `TCP`, is reliable and good for event based systems
- `SendMode::Quick` - uses `UPP`, is lossy but quicker, good for continous updates, like position etc.

To send data, it has to implement `SerBin` and `SeBin`. <br>
Generally, you should try to keep your networking to a minimum and not send every frame.

## Call client function from server side
`messenger.call_client_fn(MyClientHandle::my_client_function, <arg>, <sendmode>);`<br>
or alternatively<br>
`messenger.call_client_fn_for(MyClientHandle::my_client_function, <ClientId>, <arg>, <sendmode>);`<br>
to send to a specific client.<br>
You can gain access to `messenger: Messenger` by using `entity.mut_module::<Messenger>()`.


## Call server function from client side
`messenger.call_server_fn(MyModule::my_server_function, <arg>, <sendmode>);`<br>
You will gain access to `messenger: ClientMessenger` in most client handle contexts.

## 3.1 - Register your handle client side
`client.rs`
```rs
// add register_handlers method to existing implementation block
impl ClientMod for TestModClient {
    fn register_handlers(&self, handlers: &mut HashMap<Id, fn() -> Box<dyn ClientHandle>>) {
        handlers.insert(type_to_id::<MyClientHandle>(), || Box::new(MyClientHandle { }));
    }
}
```
## 3.2 - Register your client's remote call function(s)
`client.rs`
```rs
// add start function to existing implementation block
impl ClientHandle for MyClientHandle {
    fn start(&mut self, messenger: &mut ClientMessenger, _store: &mut DataStore) {
        messenger.register_receiver(MyClientHandle::receive_server_msg);
        messenger.call_server_fn(MyModule::receive_client_msg, "Hello from client server call function".to_string(), SendMode::Safe);
    }
}
```
## 3.3 - Add `Messenger` Module and register remote call function(s)
`server.rs`
```rs
// extend existing start method
impl Module for MyModule {
    fn start(id: &EntityId, engine: &mut Engine) where Self: Sized {
        // ...
        let entity = &mut *engine.mut_entity(id);
        entity.add_module(Messenger::new::<MyClientHandle>());
        let messenger: &mut Messenger = engine.mut_module_of(id).unwrap();
        messenger.register_receiver(MyModule::receive_client_msg);
    }
}
```
## 3.4 - Get client logon/off event and create handle
A `ConnectionListener` is a special module that provides callbacks on client logon and logoff. <br>
`messenger.add_client` and `messenger.remove_client` automatically create the `ClientHandle`. <br>
`server.rs`
```rs
// extend existing start method
impl Module for MyModule {
    fn start(id: &EntityId, engine: &mut Engine) where Self: Sized {
        // ...
        entity.add_module(ConnectionListener::new(
            |id, engine, user| {
                log!("user joined: {user}");
                let messenger: &mut Messenger = &mut *engine.mut_module_of(id);
                messenger.add_client(*user);
                messenger.call_client_fn(MyClientHandle::receive_server_msg, format!("user joined: {user}"), SendMode::Safe);
            },
            |id, engine, user| {
                log!("user left: {user}");
                let messenger: &mut Messenger = &mut *engine.mut_module_of(id);
                messenger.remove_client(user);
                messenger.call_client_fn(MyClientHandle::receive_server_msg, format!("user left: {user}"), SendMode::Safe);
            })
        );
    }
}
```
# 4 - Run the mod
You should see the messages appearing in the respective consoles.
## Logon
- `ConnectionListener` join event is called
- client is added to messenger
- client is created, sends "hello" message to server
- "user joined" message is sent to every client who is currently connected
## Logoff
- `ConnectionListener` leave event is called
- client is removed from messenger
- "user left" message is sent to every other client who is currently connected
