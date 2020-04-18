To create a simple window we need:
1. Create a new project with `cargo new project_name`
2. add miniquad to dependencies
3. In `main.rs`:
* create `struct Stage` > _for what?_
* for `Stage` implement `EventHandler` > _[miniquad::event::EventHandler](https://github.com/AKholetsky/miniquad/blob/d0686460bda94512dac288f8d06c812cc3dfce80/src/event.rs#L335) & diff from EventHandlerFree_
* override `update` and `draw` functions whith `Context` > _miniquad::graphics::Context_
* call `miniquad::start` from main function and pass:
    * `miniquad::conf::Conf` as first param > _link to better explanation_
    * closure with `miniquad::UserData` as second param > _better explanation_
