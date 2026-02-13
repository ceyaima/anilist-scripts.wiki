- takes a forum comment link as input
- processes the text of the forum comment and adds proper dates to respective requirements
  - currently using custom symbols and a list-import date of "2024-01-14". this can be changed within the "config" section of the script
- supports both anime and manga
- final text outputted to terminal and copied to clipboard

#### Why not just use awc.moe?
- to preserve the order and formatting of your requirements
- to automatically place your list import date

## Configuration
```
username = "croixph"
symbols = ["☑", "☒", "✱"]
when_empty = "2024-01-14"
```
- replace the username string with your anilist username
- symbols are completed, not completed, list import respectively
  - the script will automatically make the start and finish date of the requirement the "when_empty" date if this symbol is on the requirement
  - **!! if the symbol is not on the requirement, it will leave the dates alone**


## Example Usage
WIP