It is driven by a yaml config file:

    root: ( optional - uses the cwd, if not specified)
    sass:
      - lib
      - web/styles.css
    copy:
      - src-path: README.md
        dst-path: web/assets/about.md

#### Notes:
- As noted, the root is optional.
- In the 'sass' section: 
  - if the entry is a directory, the provided path will be
    scanned for files ending in '.sass' or '.scss'.  Those files will be added to
    the watch list.

  - If the entry is a single file, it will be added to the watch list (assuming it
    ends in '.sass' or '.scss').  This is one way to avoid other files you don't
    want watched or subdirectories you don't want scanned.

- On startup, the destination files are checked for existence.  If they are not, the
  correct procedure is invoked to create them.

- You can specify as many entries as you want.

## Installing as executable
Until I get it into the pub registry, do a git clone and:

    pub global activate --source path _(path to cloned dir)_ --overwrite

## Running
- Create a configuration file.  If 'root' is not specified, it will use the 'cwd' as
  the root path.  (If this is not correct, relative file specs will error.)

- Run _watchman_, pointing to the config file:

      watchman <-v> configfile.yaml <&>

If you specify '-v', it will output information on what it thinks it is doing.  Probably
not a bad thing to do the first couple of times you run it.

(The ampersand ('&') is for *nix/osx users to put it in background mode.)
