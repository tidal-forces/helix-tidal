# helix-tidal

Live-code [TidalCycles](https://tidalcycles.org) from [Helix](https://helix-editor.com), inspired by vim-tidal style: GHCi runs in a tmux split session next to Helix, keymaps paste code into it.
- no need for an LSP
- GHCi is the only feedback (in a separate tmux)

````
┌─────────────────┐
│    hx-tidal     │
│      │          │
│      ▼          │
│    tidal-send   │
│      │          │
│      ▼          │
│    GHCi         │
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
2. Tidal
3. Supercollider
please see [TidalCycles Docs](https://tidalcycles.org/docs/) for a comprehensive guide

Also, if not already on your system:
1. install helix (brew install helix, pacman -S helix, etc)
2. install tmux (brew install tmux, pacman -S tmux, etc)

you may add hx-tidal to your $PATH if you wish.

# starting helix-tidal

to begin live-coding!:
- simply run bin/hx-tidal with a *.tidal file (new or existing).
If no .tidal file is specified, EXAMPLE.tidal will open; N.B. it presumes you have the samples-extra sample pack installed. Please see yaxu's excellent tutorial at [TidalCycles Course I](https://tidalcycles.org/docs/patternlib/tutorials/course1) for how to get ahold of it.

## ghci in tmux

ghci will open in a separate tmux window named "tidal", which you may inspect for debugging, or navigate back to helix, through the usual tmux shortcuts:
- `Ctrl-b 1` — switch to GHCi
- `Ctrl-b 0` — return to Helix
- `Ctrl-b l` — toggle between the last two windows
- `Ctrl-b w` — list available windows

## hx-tidal script

starts appropriate tmux session, opens helix and a new ghci instance. ghci will boot tidal once.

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
- the usual tidal boot script @ $TIDAL_BOOT_PATH
- hx-to-tidal.ghci script which sets up parsing

# using hx-tidal

like vim, there are 3 modes in helix: normal, visual and insert.

- in normal and visual modes, pressing <spacebar> will open a context menu.
- in all three modes, there is the option to select text, either with <shift-arrow> keys or with the mouse
- in insert mode, the <spacebar> context menu is not available.

the following keybindings are pre-mapped in ./helix/config.toml, though you may change them to whatever is most ergonomic to your needs:

## `spacebar` menu
  
- `spacebar+t+Q` quit tidal/ ghci and close pane
- `spacebar+t+b` boot tidal if previously quit
- `spacebar+t+R` restart tidal

- `spacebar+t+t` send whole block or line to tidal (even if there is selected text)
- `spacebar+t+T` send only the selected text
- `spacebar+t+l` send a single line even within block and increment line (even if there is selected text)

- `spacebar+t+h` hush
- `spacebar+t+1` silence d1
- `spacebar+t+2` silence d2
- `spacebar+t+3` silence d3
- `spacebar+t+4` silence d4
- `spacebar+t+5` silence d5
- `spacebar+t+6` silence d6
- `spacebar+t+7` silence d7
- `spacebar+t+8` silence d8
- `spacebar+t+9` silence d9

## `ctrl` keys

- `ctrl+shift+q` quit tidal/ ghci and close pane

- `ctrl+t` send whole block or line to tidal (even if there is selected text)
- `ctrl+shift+t` send only the selected text
- `ctrl+l` send a single line even within block and increment line (even if there is selected text)

- `ctrl+h` hush

# how helix communicates with ghci

````
Helix
  │
  │  selected text (stdin)
  ▼
tidal-send ──── write ────► temp file
  │                            │
  │  tmux send-keys            │
  │  :hxsend <filepath>        │
  ▼                            │
GHCi                           │
  │                            │
  └── hxSend ◄── read/delete ──┘
        │
        └── formatTidal
              ├── expandTabs
              └── wrapBlock
                    │
                    ▼
              GHCi evaluates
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

helix's mip (match inside paragraph) combined with Haskell string parsing made things really simple! Parsing is done by 3 functions in 7 lines of code, in hx-to-tidal.ghci:
- expandTabs :: String -> String   --to clean up line breaks and tab spacing
- wrapBlock :: String -> String    --to wrap in ":{ ... :}" for ghci to handle
- formatTidal :: String -> String  --to put the above two together

NB: though the parsing functions do not vim-tidal's _EscapeText_tidal, that implementation provided valuable reference that we need to
1. remove the line bread \r, replace tab with 4 spaces 
2. remove leading/ trailing blank lines
3. split at blank lines to get code blocks
4. if code blck is multi-line, wrap in the ghci ":{ ... :}" syntax
5. terminate line with \n
