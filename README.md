# helix-tidal

Live-code [TidalCycles](https://tidalcycles.org) from [Helix](https://helix-editor.com), inspired by vim-tidal style: GHCi runs in a tmux split sessino next to Helix, keymaps paste code into it.
-no LSP
-no read-back
-GHCi pane is only feedback

# files

helix-tidal/
├── .helix/
│   ├── config.toml
│   └── languages.toml
├── bin/
│   ├── hx-tidal
│   ├── tidal-boot
│   ├── tidal-send
│   └── hx-to-tidal.ghci
├── example.tidal
├── LICENSE.md
└── README.md


# installation

As usual:
Haskell
Tidal
Supercollider

Also:
...install helix
...install tmux

Work to do once:
...merge this repo's helix/config.toml into ~/.config/helix/config.toml
...set up bin/tidal-boot and bin/tidal-send on $PATH

Every time:
start bin/hx-tidal with a *.tidal file

# hx-tidal script

starts appropriate tmux session and opens helix inside

# boot file

bin/tidal-boot start ghci with appropriate
- packages
- the usual tidal boot script @ $TIDAL_BOOT_PATH
- hx-to-tidal.ghci script which sets up parsing


# how helix communicates with ghci

NB: not so much like vim-tidal's _EscapeText_tidal though it provided valuable reference that we needed to
1. remove the line bread \r, replace tab with 4 spaces 
2. remove leading/ trailing blank lines
3. split at blank lines to get code blocks
4. if code blck is multi-line, wrap in the ghci ":{ ... :}" syntax
5. terminate line with \n

NB: 
--comment about vim-tidal commands

--describe tidal-send

The great thing is that Helix's mip (match inside paragraph) combined with Haskell string parsing made things really simple. Parsing is done by 3 functions in 7 lines of code, in hx-to-tidal.ghci

--describe hxSend
