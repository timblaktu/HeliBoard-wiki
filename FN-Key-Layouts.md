# FN Key Layouts

The FN (Function) key feature in HeliBoard allows you to create layouts where certain keys have different functions when the FN key is pressed. This is similar to laptop keyboards where FN+key combinations provide additional functionality.

## What is the FN Key Feature?

The FN key is a toggle key that modifies the behavior of other keys when active. When you press the FN key, it toggles between ON and OFF states, and other keys can have different outputs depending on the FN state.

### Key Features:
- **Toggle Mode**: Press FN once to turn it on, press again to turn it off
- **Visual Feedback**: Toast notifications show "FN ON" and "FN OFF" 
- **Vim Navigation**: Use hjkl keys for arrow movement when FN is active
- **Function Keys**: Access F1-F12 through number row combinations
- **Custom Mappings**: Any key can have different behavior with FN active

## How to Use FN Key Layouts

### Installation
1. Open HeliBoard settings
2. Go to **Languages & Layouts**
3. Add a new layout with "No language" selected  
4. Choose **"Load from file"**
5. Copy one of the JSON examples below into a file and import it

### Usage
1. Press the **FN** key to toggle it on (you'll see "FN ON" toast)
2. Press other keys to get their FN-modified behavior
3. Press **FN** again to toggle it off (you'll see "FN OFF" toast)

## Creating FN Key Layouts

### Basic FN Selector Syntax

Use the `fn_selector` to define keys that change when FN is active:

```json
{
  "$": "fn_selector",
  "normal": { "label": "h" },
  "fn": { "code": -21, "label": "←" }
}
```

### FN Key Definition

The FN key itself is defined with code `-5`:

```json
{ "code": -5, "label": "FN" }
```

### Key Code Reference

Use these codes for special keys in your FN mappings:

#### Arrow Keys
- `LEFT = -21` (←)
- `UP = -23` (↑) 
- `RIGHT = -22` (→)
- `DOWN = -24` (↓)

#### Function Keys  
- `F1 = -10028` through `F12 = -10039`

#### Navigation
- `HOME = -27`
- `END = -28` 
- `PAGE_UP = -10010`
- `PAGE_DOWN = -10011`

#### Word Movement
- `WORD_LEFT = -10020` (W←)
- `WORD_RIGHT = -10021` (W→)

#### Special Keys
- `INSERT = -10018`
- `ESCAPE = -10017` 
- `TAB = -10001`

## Example Layouts

### 1. QWERTY with FN Navigation

A standard QWERTY layout with vim-style navigation and function keys:

```json
[
  [
    {
      "$": "fn_selector",
      "normal": { 
        "$": "case_selector",
        "lower": { "label": "q" },
        "upper": { "label": "Q" }
      },
      "fn": { "label": "Q" }
    },
    {
      "$": "fn_selector",
      "normal": { 
        "$": "case_selector",
        "lower": { "label": "w" },
        "upper": { "label": "W" }
      },
      "fn": { "code": -10017, "label": "ESC" }
    },
    {
      "$": "fn_selector",
      "normal": { 
        "$": "case_selector",
        "lower": { "label": "e" },
        "upper": { "label": "E" }
      },
      "fn": { "code": -10001, "label": "TAB" }
    }
  ],
  [
    {
      "$": "fn_selector",
      "normal": { 
        "$": "case_selector",
        "lower": { "label": "h" },
        "upper": { "label": "H" }
      },
      "fn": { "code": -21, "label": "←" }
    },
    {
      "$": "fn_selector", 
      "normal": {
        "$": "case_selector",
        "lower": { "label": "j" },
        "upper": { "label": "J" }
      },
      "fn": { "code": -24, "label": "↓" }
    },
    {
      "$": "fn_selector",
      "normal": {
        "$": "case_selector", 
        "lower": { "label": "k" },
        "upper": { "label": "K" }
      },
      "fn": { "code": -23, "label": "↑" }
    },
    {
      "$": "fn_selector",
      "normal": {
        "$": "case_selector",
        "lower": { "label": "l" },
        "upper": { "label": "L" }
      },
      "fn": { "code": -22, "label": "→" }
    }
  ]
]
```

### 2. FortyHacker Terminal Layout

A terminal-optimized layout based on the 40% mechanical keyboard layout with number row and direct arrow access:

#### Main Layout (fortyhacker_terminal.json)
```json
[
  [
    { "$": "case_selector", "lower": { "label": "`" }, "upper": { "label": "~" } },
    { "$": "case_selector", "lower": { "label": "1" }, "upper": { "label": "!" } },
    { "$": "case_selector", "lower": { "label": "2" }, "upper": { "label": "@" } },
    { "$": "case_selector", "lower": { "label": "3" }, "upper": { "label": "#" } },
    { "$": "case_selector", "lower": { "label": "4" }, "upper": { "label": "$" } },
    { "$": "case_selector", "lower": { "label": "5" }, "upper": { "label": "%" } },
    { "$": "case_selector", "lower": { "label": "6" }, "upper": { "label": "^" } },
    { "$": "case_selector", "lower": { "label": "7" }, "upper": { "label": "&" } },
    { "$": "case_selector", "lower": { "label": "8" }, "upper": { "label": "*" } },
    { "$": "case_selector", "lower": { "label": "9" }, "upper": { "label": "(" } },
    { "$": "case_selector", "lower": { "label": "0" }, "upper": { "label": ")" } },
    { "$": "case_selector", "lower": { "label": "-" }, "upper": { "label": "_" } },
    { "$": "case_selector", "lower": { "label": "=" }, "upper": { "label": "+" } }
  ],
  [
    { "label": "Tab", "code": -10001, "width": 0.15 },
    {
      "$": "fn_selector",
      "normal": { "label": "q" },
      "fn": { "code": -10028, "label": "F1" }
    },
    {
      "$": "fn_selector", 
      "normal": { "label": "w" },
      "fn": { "code": -10029, "label": "F2" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "e" },
      "fn": { "code": -10030, "label": "F3" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "r" },
      "fn": { "code": -10031, "label": "F4" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "t" },
      "fn": { "code": -10032, "label": "F5" }
    },
    {
      "$": "fn_selector", 
      "normal": { "label": "y" },
      "fn": { "code": -10033, "label": "F6" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "u" },
      "fn": { "code": -10034, "label": "F7" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "i" },
      "fn": { "code": -10035, "label": "F8" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "o" },
      "fn": { "code": -10036, "label": "F9" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "p" },
      "fn": { "code": -10037, "label": "F10" }
    },
    { "$": "case_selector", "lower": { "label": "[" }, "upper": { "label": "{" } },
    { "$": "case_selector", "lower": { "label": "]" }, "upper": { "label": "}" } },
    { "$": "case_selector", "lower": { "label": "\\" }, "upper": { "label": "|" } }
  ],
  [
    { "code": -5, "label": "FN", "width": 0.15 },
    {
      "$": "fn_selector",
      "normal": { "label": "a" },
      "fn": { "code": -10017, "label": "ESC" }
    },
    {
      "$": "fn_selector", 
      "normal": { "label": "s" },
      "fn": { "code": -27, "label": "HOME" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "d" },
      "fn": { "code": -28, "label": "END" }
    },
    { "label": "f" },
    { "label": "g" },
    {
      "$": "fn_selector",
      "normal": { "label": "h" },
      "fn": { "code": -21, "label": "←" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "j" },
      "fn": { "code": -24, "label": "↓" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "k" },
      "fn": { "code": -23, "label": "↑" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "l" },
      "fn": { "code": -22, "label": "→" }
    },
    { "$": "case_selector", "lower": { "label": ";" }, "upper": { "label": ":" } },
    { "$": "case_selector", "lower": { "label": "'" }, "upper": { "label": "\"" } },
    { "label": "action", "width": 0.15 }
  ],
  [
    { "label": "shift", "width": 0.15 },
    { "label": "z" },
    { "label": "x" },
    { "label": "c" },
    { "label": "v" },
    { "label": "b" },
    { "label": "n" },
    { "label": "m" },
    { "$": "case_selector", "lower": { "label": "," }, "upper": { "label": "<" } },
    { "$": "case_selector", "lower": { "label": "." }, "upper": { "label": ">" } },
    { "$": "case_selector", "lower": { "label": "/" }, "upper": { "label": "?" } },
    { "label": "delete", "width": 0.1 }
  ]
]
```

#### Functional Layout (fortyhacker_fn_functional.json)
```json
[
  [
    { "code": -10017, "label": "ESC", "width": 0.08 },
    { "label": "alt", "code": -10046, "width": 0.08 },
    { "label": "space", "width": -1 },
    { "code": -21, "label": "←", "width": 0.08 },
    { "code": -24, "label": "↓", "width": 0.08 },
    { "code": -23, "label": "↑", "width": 0.08 },
    { "code": -22, "label": "→", "width": 0.08 }
  ]
]
```

### 3. Programmer Layout with FN

Optimized for programming with quick access to brackets and symbols:

```json
[
  [
    {
      "$": "fn_selector",
      "normal": { "label": "1" },
      "fn": { "code": -10028, "label": "F1" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "2" },
      "fn": { "code": -10029, "label": "F2" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "[" },
      "fn": { "label": "{" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "]" },
      "fn": { "label": "}" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "(" },
      "fn": { "label": "<" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": ")" },
      "fn": { "label": ">" }
    }
  ]
]
```

### 4. Vim Layout with FN

Designed specifically for vim users with comprehensive vim key mappings:

```json
[
  [
    {
      "$": "fn_selector",
      "normal": { "label": "h" },
      "fn": { "code": -21, "label": "←" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "j" },
      "fn": { "code": -24, "label": "↓" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "k" },
      "fn": { "code": -23, "label": "↑" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "l" },
      "fn": { "code": -22, "label": "→" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "w" },
      "fn": { "code": -10020, "label": "W←" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "b" },
      "fn": { "code": -10021, "label": "W→" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "0" },
      "fn": { "code": -27, "label": "HOME" }
    },
    {
      "$": "fn_selector",
      "normal": { "label": "$" },
      "fn": { "code": -28, "label": "END" }
    }
  ]
]
```

## Tips for Creating Custom FN Layouts

1. **Start Simple**: Begin with basic arrow key mappings (hjkl → arrows)
2. **Use Function Keys**: Map number row to F1-F12 for IDE shortcuts
3. **Add Navigation**: Include Home, End, Page Up/Down for document navigation
4. **Consider Context**: Design mappings that make sense for your workflow
5. **Test Thoroughly**: Import and test your layout before finalizing

## Functional Layouts with FN

You can also create functional layouts (the bottom row with space, shift, etc.) that work with the FN key. These layouts control the surrounding keys of your main layout.

### Basic FN Functional Layout

```json
[
  [
    { "code": -5, "label": "FN", "width": 0.11 },
    { "type": "placeholder" },
    { "label": "delete", "width": 0.15 }
  ],
  [
    { "label": "shift", "width": 0.15 },
    { "type": "placeholder" }
  ],
  [
    { "label": "symbol_alpha", "width": 0.15 },
    { "label": "comma" },
    { "label": "space" },
    { "label": "period" },
    { "label": "action", "width": 0.15 }
  ]
]
```

## Advanced Features

### Combining with Case Selectors

You can combine FN selectors with case selectors for even more functionality:

```json
{
  "$": "fn_selector",
  "normal": { 
    "$": "case_selector",
    "lower": { "label": "a" },
    "upper": { "label": "A" }
  },
  "fn": { "code": -10017, "label": "ESC" }
}
```

### Multiple FN States

While the current implementation supports toggle mode (ON/OFF), you can create complex mappings by combining multiple selectors.

## Troubleshooting

### FN Key Not Working
- Ensure the FN key has code `-5`
- Check that your layout uses `fn_selector` properly
- Verify key codes are correct (negative values for special keys)

### Keys Not Changing with FN
- Make sure you're using the correct `fn_selector` syntax
- Check that both "normal" and "fn" states are defined
- Ensure the JSON syntax is valid

### Layout Not Loading
- Validate your JSON syntax using a JSON validator
- Check that all required fields are present
- Ensure file encoding is UTF-8

## Getting Help

If you need help creating custom FN key layouts:

1. Check the [main Layouts documentation](Layouts.md)
2. Study the examples above
3. Test your layouts incrementally
4. Ask for help in the HeliBoard community

The FN key feature opens up powerful customization possibilities for power users who want laptop-like functionality on their mobile keyboards!