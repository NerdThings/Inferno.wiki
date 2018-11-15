# Changes since InfernoClassic
Aside from the fact we have switched to C++, here are some of the key changes we have currently made.

## API Changes
These are changes in the structure of the library.
- Renderer no longer batches items, it draws as and when it is told to.
- GameState has been replaced by State, which has a different API.
- States no longer force a Camera or User Interface render, this means you have to implement the use of them yourself.
- Almost all of the GameWindow API has changed, and is planned to change again.

## Gameplay Changes
These changes are noticeable within a game.
- Currently, there are no noticeable changes.

## New Features
These are features that did not exist in InfernoClassic. The only features listed here will relate to previous plans for InfernoClassic.
- Currently, no new features have been implemented.