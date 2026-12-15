# Audio Player (C++)

Data structures course project: a playlist for an audio player, built on a doubly linked list.

> Status: work in progress. The playlist class is started; the menu in `main.cpp` is not finished yet.

## Planned features

- Add tracks by file path
- Move to the next and previous track
- Keyboard navigation in the console

## Files

- `Node.h`: doubly linked list node (track path, next, previous)
- `Playlist.cpp`: `add_path`, `Next_path`, `Previous_path`
- `main.cpp`: menu (in progress)

Built with Visual Studio (`Audio_Player.sln`). Uses `conio.h`, so it targets Windows.
