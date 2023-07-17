### Welcome to the `rusty-graphics` wiki!
I will be documenting my progress through the few milestones I have sent for myself. I will discuss my missteps and successes with every aspect of the project (including the needlessly complex Github repo).

#### Building
Follow the [Installation](https://github.com/manorajesh/rusty-graphics#installation) section of the `README.md`. It is quite simply as `cargo` will manage all the dependencies (you will obviously need `cargo` and the Rust toolchain to build this project). I also plan to maintain releases for each game version once there is a playable prototype.

#### Usage
You can use the `wasd` keys alongside the mouse for player movement and viewport tracking respectively. At it's current state, there is little gameplay as you can simply traverse the empty basic image map I created.

#### Focus of the Project
This project started out as a basic 2D raycaster as I was inspired by the original DOOM and Wolfenstein engines. I obviously wanted to do it [Civil War Reenactment Style](https://www.reddit.com/r/programming/comments/wu56a0/comment/ilauaz0/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button) with the `winit` and `pixels` crate which provide no hand-holding outside of `pixels` hardware acceleration (working doing that myself as well).