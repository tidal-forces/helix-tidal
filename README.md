# helix-tidal

Live-code [TidalCycles](https://tidalcycles.org) from [Helix](https://helix-editor.com), inspired by vim-tidal: ghci runs in a tmux window behind helix,
- no need to install any LSP
- ghci provides feedback (in a separate tmux widow)

````
┌─────────────────┐
│    hx-tidal     │
│      │          │
│      ▼          │
│    tidal-send   │
│      │          │
│      ▼          │
│    ghci         │
└─────────────────┘
       │
       ▼
    TidalCycles
       │ OSC
       ▼
    SuperDirt
       │
       ▼
    speakers / PA / headphones
       │
       ▼
    ears ───► happiness
````

## files
````
helix-tidal/
├── .helix/
│   ├── config.toml
│   └── languages.toml
├── bin/
│   ├── hx-tidal
│   ├── tidal-boot
│   ├── tidal-send
│   └── hx-to-tidal.ghci
├── EXAMPLE.tidal
├── LICENSE.md
└── README.md
````

# installation

As usual, please set up:
1. Haskell
2. Tidal libraries
3. Supercollider + SuperDirt

please see [TidalCycles Docs](https://tidalcycles.org/docs/) for a comprehensive guide

Also, if not already on your system:
1. install helix (brew install helix, pacman -S helix, etc)
2. install tmux (brew install tmux, pacman -S tmux, etc)

you may add hx-tidal to your $PATH if you wish and run it from wherever; it will still work as long as the bin/ and .helix/ directories are intact.

# starting helix-tidal

to begin live-coding:
- start Supercollider
- simply run bin/hx-tidal with a *.tidal file (new or existing). Make sure you are not in any tmux session!

If no .tidal file is specified, EXAMPLE.tidal will open; N.B. it presumes you have the samples-extra sample pack installed. Please see yaxu's excellent tutorial at [TidalCycles Course I](https://tidalcycles.org/docs/patternlib/tutorials/course1) for how to get ahold of it.

## ghci in tmux

ghci will open in a separate tmux window named "tidal", which you may inspect for debugging, or navigate back to helix, through the usual tmux shortcuts:
- `Ctrl-b 1` — switch to GHCi
- `Ctrl-b 0` — return to Helix
- `Ctrl-b l` — toggle between the last two windows
- `Ctrl-b w` — list available windows

## hx-tidal script

starts tmux session, opens helix and runs a new ghci instance. ghci will then boot tidal once.

````
hx-tidal my-file.tidal
        │
        ▼
    tmux session
    ├── hx-tidal   Helix
    └── tidal      GHCi
````

## boot file

bin/tidal-boot starts ghci with appropriate
- package for imports
- the usual tidal boot script at your $TIDAL_BOOT_PATH (if missing, will attempt to find and set this)
- the hx-to-tidal.ghci script which sets up parsing and hxsend

# using hx-tidal

like vim, there are 3 modes in helix: normal, visual and insert:

- in normal and visual modes, pressing `spacebar` will open a context menu
- in all three modes, there is the option to select text, either with `shift-arrow` keys or with the mouse
- in insert mode, the `spacebar` context menu is not available.

the following keybindings are pre-mapped in ./helix/config.toml, though you may change them to whatever is most ergonomic to your needs:

## `spacebar` menu

available in normal and select modes:

| key | action |
|-----|--------|
| `space t Q` | quit tidal and close ghci window |
| `space t b` | boot tidal |
| `space t R` | restart tidal |
| `space t t` | evaluate block |
| `space t T` | evaluate selection |
| `space t l` | evaluate line and advance |
| `space t h` | hush |
| `space t 1–9` | silence d1–d9 |

## `ctrl` keys

available in normal, select and insert modes:

| key | action |
|-----|--------|
| `ctrl+shift+q` | quit tidal and close ghci window |
| `ctrl+t` | evaluate block |
| `ctrl+shift+t` | evaluate selection (select mode only) |
| `ctrl+l` | evaluate line and advance |
| `ctrl+h` | hush |

# how helix communicates with ghci

````
hx-tidal
  │
  │  selected text (stdin)
  ▼
tidal-send ──── write ────► temp file
  │                            │
  │  tmux send-keys            │
  │  :hxsend <filepath>        │
  ▼                            │
ghci                           │
  │                            │
  └── hxSend ◄── read/delete ──┘
        │
        └── formatTidal
              ├── expandTabs
              └── wrapBlock
                    │
                    ▼
              ghci evaluates
                    │
                    ▼
               TidalCycles
                    │ OSC
                    ▼
                SuperDirt
````

## tidal-send

tidal-send
- creates a temporary file and pipes stdin from selected text in helix to it,
- then executes :hxsend on the file via the ghci instance in the other tmux window.

## hxSend

hxSend is a function in hx-to-tidal.ghci that
- gets the tempfile created by tidal-send,
- sends that through formatTidal to parse it and pass the output to ghci, and then
- deletes the tempfile.
- it is defined in ghci as :hxsend.

## hx-to-tidal

helix's mip (match inside paragraph) combined with Haskell string parsing makes things really simple! Parsing is done by 3 functions in 7 lines of code, in hx-to-tidal.ghci:
- expandTabs :: String -> String   --to clean up line breaks and tab spacing
- wrapBlock :: String -> String    --to wrap in ":{ ... :}" for ghci to handle
- formatTidal :: String -> String  --to put the above two together

NB: though the parsing functions do not resembel vim-tidal's _EscapeText_tidal, that implementation provided valuable reference that we need to
1. remove the line bread \r, replace tab with 4 spaces 
2. remove leading/ trailing blank lines
3. split at blank lines to get code blocks
4. if code blck is multi-line, wrap in the ghci ":{ ... :}" syntax
5. terminate line with \n

# TODO

1. better and more documentation
2. test on older terminals, ssh
3. reconsider `ctrl` buttons for `shift` and `H`
4. check reboot command and consider purpose
5. run from an already-started tmux
6. check ghci version on startup (>=9.0)
7. hx-tidal symlink issues?
8. rework parsing to account for blocks with multiple top-level commands (d1 $ ..., d2 $ ...) or with multiple line breaks if in selection mode
