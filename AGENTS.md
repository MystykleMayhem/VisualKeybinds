# ESO Addon Development Rules (Lua 5.1 & XML)

## Runtime & Language Constraints
- **Lua Version:** Elder Scrolls Online uses **Lua 5.1** (LuaJIT-compatible). Never use Lua 5.2+ features such as `goto`, bitwise operators (`&`, `|`, `~`, `<<`, `>>`), `table.unpack` (use `unpack`), or integer division (`//`).
- **Read-Only Scope:** This addon is strictly a passive, informational overlay. Never call `BindKeyToAction`, `UnbindKeyFromAction`, `CreateDefaultActionBind`, or any API that alters user keybindings or game state.
- **No External Libraries:** Do not import or depend on `LibAddonMenu-2.0`, `LibStub`, or external frameworks. Use native `ZO_*` controls and `ZO_SavedVars`.

## ESO XML & UI Guidelines
- **Root Element:** Every XML file must use `<GuiXml>` as its root tag.
- **Native Templates:** Inherit from valid ESO base templates such as `ZO_DefaultBackdrop`, `ZO_ThinBackdrop`, `ZO_ComboBox`, `ZO_DefaultButton`, and `ZO_Label`.
- **Control Naming:** Every named XML control (`name="..."`) becomes a global variable in `_G`. Prefix all XML control names with `VisualKeybinds_` to prevent collisions with base-game or third-party controls.
- **Event Registration:** Register game events via `EVENT_MANAGER:RegisterForEvent("VisualKeybinds", EVENT_*, callback)` and unregister `EVENT_ADD_ON_LOADED` immediately after initialization.

## ESO Keycode & Input Constants
- Standard keyboard keys use `KEY_*` globals (e.g., `KEY_A` through `KEY_Z`, `KEY_0` through `KEY_9`, `KEY_LSHIFT`, `KEY_RSHIFT`, `KEY_CTRL`, `KEY_ALT`, `KEY_SPACEBAR`, `KEY_ENTER`, `KEY_ESCAPE`, `KEY_TAB`, `KEY_BACKSPACE`, `KEY_CAPSLOCK`, `KEY_OEM_1` through `KEY_OEM_7`, `KEY_OEM_PLUS`, `KEY_OEM_MINUS`, `KEY_OEM_COMMA`, `KEY_OEM_PERIOD`).
- Mouse inputs use `KEY_MOUSE_LEFT`, `KEY_MOUSE_RIGHT`, `KEY_MOUSE_MIDDLE`, `KEY_MOUSE_4`, `KEY_MOUSE_5`, `KEY_MOUSE_WHEEL_UP`, and `KEY_MOUSE_WHEEL_DOWN`.
- Always verify `keyCode ~= KEY_INVALID` (or `keyCode > 0`) before storing a binding from `GetActionBindingInfo`.

## Versioning & Changelog
- **Version Format:** `release_number.code_alteration.text_alteration` (kept in sync with `## Version` and `## AddOnVersion` in `VisualKeybinds/VisualKeybinds.txt`).
  - `release_number`: Controlled manually by the user — only increment when explicitly instructed.
  - `code_alteration`: Increment whenever any `.lua` file is altered.
  - `text_alteration`: Increment whenever `VisualKeybinds/VisualKeybinds.txt` is altered.
- **Changelog:** Maintain a bulleted changelog grouped by version in `VisualKeybinds/Changelog.txt`. Editing `Changelog.txt` does **not** increment the version.
