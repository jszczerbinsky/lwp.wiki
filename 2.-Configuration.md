# Create custom configuration file
## Linux
- Copy default config file to `.config/lwp/lwp.cfg`:
```shell
mkdir ~/.config/lwp
cp /etc/lwp.cfg ~/.config/lwp/lwp.cfg
```

## Windows
- Press <kbd>⊞ Win</kbd> + <kbd>R</kbd>
- Type `%appdata%` and press `Ok`
- Create new directory and name it `lwp`
- Copy file `C:\Program Files\lwp\defaultWin.cfg` to directory created in the previous step and rename it to `lwp.cfg`
- Open `lwp.cfg` in notepad

# Using config file

- Do not put spaces between `=` and values
- Do not leave trailing spaces
- Comments start with `#`
- Do not put strings in quotation marks

## Available options:

|  Type  |      Name    | Description |
| ------ | ------------ | ----------- |
| string | path         | Absolute path to wallpaper directory |
| int    | count        | Wallpaper layers count |
| float  | smooth       | Smooth movement multipler |
| float  | movementX    | Mouse sensitivity in X axis |
| float  | movementY    | Mouse sensitivity in Y axis |
| int    | monitors     | Specified monitors count |
| int    | monitor[n]_x | Position of nth monitor in X axis |
| int    | monitor[n]_y | Position of nth monitor in Y axis |
| int    | monitor[n]_w | Width of nth monitor |
| int    | monitor[n]_h | Height of nth monitor |


