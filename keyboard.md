# Keyboard stuff

These are just some notes on how I configure my Ducky One 2 Mini.

## Tab as Fn

Hold `Fn+Alt+K` for 5 seconds, then press Capslock until it's
the same color as `Fn`.  Press `Esc` to exit.

## Custom Macros

| Layer   | Key   | Function   | Default    |
|---------|-------|------------|------------|
| `Fn`    | `H`   | left arrow | `Fn+J`     |
| `Fn`    | `J`   | down arrow | `Fn+K`     |
| `Fn`    | `K`   | up arrow   | `Fn+I`     |
| `Fn`    | `Z`   | prev track | `Fn+Win+G` |
| `Fn`    | `X`   | play/pause | `Fn+Win+D` |
| `Fn`    | `C`   | next track | `Fn+Win+F` |
| `Fn`    | `Space`   | return | `Return` |

In short, `Fn` omitted:
* `H`, `J`
* `J`, `K`
* `K`, `I`
* `Z`, `Win+G`
* `X`, `Win+D`
* `C`, `Win+F`
* `Space`, `Return`

(Note that `Fn+L` for right arrow is default.)

To program the macros, do the following, repeating steps 2 to 4 for all
macros.
1. `Fn+Alt+Tab` for 3 secs (enter recording)
2. Press _Layer_+_Key_
3. Press _Default_ combination
4. `Fn+Alt+Tab` for 1 sec (finish recording)
5. `Fn+Alt+Tab` for 1 sec (exit recording)

## Colors

Setup:

1. `Fn+Alt+Caps` for 3 secs
2. `G` for 1st CM
3. `Caps+Space`, then `9`, then hit all keys in top 2 rows
4. `Caps+Space`, then `0`, then hit all keys in middle row
5. `Caps+Space`, then `-`, then hit all keys in bottom 2 rows
6. `Caps+LShift` to finish recording

Activation:
`Fn+Alt+G` cycles through states of CM1 (off, full, breathe).
To make `Tab` light up correctly:
`Fn+Alt+T` until in solid light mode,
then `Fn+Alt+Space`, then `0` for correct color.

## For other keyboards

For other keyboards, such as on my laptop, I've recreated the same
macros using `xmodmap`, see
[here](https://github.com/jakobbbb/dotfiles/tree/main/.config/xmodmap).
Since to at least get the HJKL arrow keys on Windows, I use
an [AHK script](https://github.com/jakobbbb/dotfiles/blob/main/misc/hjkl.ahk).
