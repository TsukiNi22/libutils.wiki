> [!NOTE]
> Section `_IOManip` (from `_Manip`) · Namespace `utils::iomanip` · Headers `utils/manip/iomanip/`

Functions returning the ANSI escape sequences (to write on a terminal) and readers for the terminal reports.

## Table of Contents
 - [Styles](#styles)
 - [Colors](#colors)
 - [Cursor & screen](#cursor--screen)
 - [Modes](#modes)
 - [Reports](#reports)
 - [Special characters](#special-characters)
 - [Example](#example)

## Styles

| Function | Sequence |
| -------- | -------- |
| `reset()` | `ESC[0m` |
| `strong()`, `dark()`, `italic()`, `underlined()` | `1`, `2`, `3`, `4` |
| `flashing_slow()`, `flashing_fast()` | `5`, `6` |
| `reversed()`, `hide()`, `bar()` | `7`, `8`, `9` |
| `monospace()`, `framed()`, `encircled()`, `overlined()` | `50`, `51`, `52`, `53` |
| `exposant()`, `indice()` | `73`, `74` (rarely supported) |
| `<style>_reset()` | the matching reset (`strong_reset()` / `dark_reset()` = `22`, `flashing_*_reset()` = `25`...) |
| `set_style(Style)` / `set_style({Style, ...})` | one sequence for several `Style` values |
| `reset_style(ResetStyle)` / `reset_style({ResetStyle, ...})` | same for the resets |

> [!NOTE]
> The codes follow ECMA-48 / xterm since `v3.0.0` (the slow / fast blink were swapped, the bold reset was `21`).

## Colors

| Function | Description |
| -------- | ----------- |
| `color(Color)` / `color(BackColor)` | 16 colors (`Black`... `BrightWhite`, `Default`) for the text / background |
| `color_id(id)`, `back_color_id(id)`, `underline_color_id(id)` | 256 colors palette |
| `color_rgb(r, g, b)`, `back_color_rgb(r, g, b)`, `underline_color_rgb(r, g, b)` | True colors |

## Cursor & screen

| Function | Description |
| -------- | ----------- |
| `up(n)`, `down(n)`, `right(n)`, `left(n)` | Move the cursor |
| `next_line(n)`, `previous_line(n)`, `column(col)`, `pos(row, col)` | Move to a line / column / position |
| `save_cur()`, `load_cur()`, `show_cur()`, `hide_cur()` | Cursor state |
| `screen()`, `screen_start()`, `screen_end()`, `scrollback_buffer()` | Clear the screen (all / to the start / to the end / history) |
| `line()`, `line_start()`, `line_end()` | Clear the line |
| `scroll_up(n)`, `scroll_down(n)` | Scroll |
| `save_screen()`, `load_screen()` | Alternate screen |
| `hyperlink(display, link)`, `file_hyperlink(display, path)` | Clickable links (OSC 8) |
| `esc()`, `csi(code)` | Raw `ESC` / `ESC[` + code |

## Modes

| Functions | Description |
| --------- | ----------- |
| `wrapping_enable()` / `wrapping_disable()` | Line wrapping |
| `inverted_color_enable()` / `inverted_color_disable()` | Inverted screen colors |
| `mouse_tracking_enable()` / `_disable()` | Mouse clicks reports (classic) |
| `mouse_move_tracking_enable()` / `_disable()` | Mouse moves reports |
| `mouse_adv_tracking_enable()` / `_disable()` | SGR mouse reports |
| `report_focus_enable()` / `report_focus_disabled()` | Focus in / out (`ESC[I` / `ESC[O`) |
| `report_past_enable()` / `report_past_disable()` | Bracketed paste (`ESC[200~ ... ESC[201~`) |
| `enable_ansi()` | Windows: enable the virtual terminal mode of the console (the sequences are interpreted), call it once at the start; `true` on Unix (nothing to do) |

## Reports

| Function | Description |
| -------- | ----------- |
| `get_pos()` | Ask the cursor position (the terminal answers `ESC[row;colR`) |
| `read_cursor_position()` | Read that answer on stdin, `{row, col}` (`{-1, -1}` when invalid) |
| `read_mouse_event()` | Read a classic mouse report (`ESC[M` + 3 bytes), returns `MouseEvent{button, x, y}` |
| `read_advanced_mouse_event()` | Read an SGR report (`ESC[<b;x;yM`), returns `AdvancedMouseEvent{button, x, y, pressed}` |

`MouseButton`: `Left`, `Right`, `Middle`, `Release`, `Unknown`. Invalid reports throw `ANSIMouseEvent`.

## Special characters
`utils::iomanip::Char` (`enum class: char`): the ASCII control characters `NUL`, `SOH`... `ESC`, `DEL` and `EOF` (`static_cast<char>(utils::iomanip::Char::ESC)`).

## Example
```cpp
#define _IOManip
#include <utils/utils.hpp>

using namespace std::string_literals;
std::cout << utils::iomanip::set_style({utils::iomanip::Style::Strong, utils::iomanip::Style::Underlined})
          << utils::iomanip::color(utils::iomanip::Color::Red) << "error" << utils::iomanip::reset()
          << " see " << utils::iomanip::hyperlink("the wiki", "https://github.com/TsukiNi22/libutils/wiki") << std::endl;
```
