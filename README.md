## My XTerm Terminal Customization

#### Usage
- Clone it and copy `dot_files/.Xresources` to `/home/[username]/.Xresources`
- Go to the location of `.Xresources`, then enter this command:
```sh
xrdb -merge .Xresources
```
- Now, close the terminal and open it again, then you can see your changes.
##
#### Add shortcut to open the XTerm terminal
- Open your Linux settings
- Go to keyboard section
- Click On `View and Customize Shortcuts` **Or** `Keyboard Shortcuts -> View and Customize Shortcuts`
- Scroll and click on `Custom Shortcuts`
- Click On `+`
- Name: `XTerm` &emsp; command: `xterm` &emsp; Shortcut: `ctrl + alt + t` 

---

## My ZSH Theme Customization

### Usages
- Clone the repository or just copy `macos_terminal.zsh-theme` to `/home/[username]/.oh-my-zsh/themes/`.

### Notes
I made this in my free time, based on the source code of other themes. I use it now, and I especially like it because *I made it*-it makes me feel cool.

---


## My Alacritty Terminal Emulator Customization

### Usages
1. Clone the repository or just copy the `alacritty.toml` file to the `/home/[username]/.config/alacritty/` path. But consider that there's other paths you could work with, I'll mention the Alacritty suggestion then with its documentation.
#### Paths For `alacritty.toml`
- `$XDG_CONFIG_HOME/alacritty/alacritty.toml`
- `$XDG_CONFIG_HOME/alacritty.toml`
- `$HOME/.config/alacritty/alacritty.toml`
- `$HOME/.alacritty.toml`
- `/etc/alacritty/alacritty.toml`


### Notes
Again, I made this in my free time, according to what **Alacritty** website and repository suggested.
Nowadays I really work with this terminal emulator and I really like it, it made me read some Rust!

### Links
- [Alacritty GitHub Repository](https://github.com/alacritty/alacritty)
- [Alacritty Configuration Documents](https://alacritty.org/config-alacritty.html)
- [Alacritty Installation Guide](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)

---

## My Vim Configuration

### Usages
1. Clone the repository or copy `dot_files/.vimrc` to `/home/[username]/.vimrc`.
2. Install [Vundle](https://github.com/VundleVim/Vundle.vim) in `~/.vim/bundle/Vundle.vim`.
3. Open Vim and run `:PluginInstall` to install the configured plugins.
4. Restart Vim to apply the configuration.

### Features
- Vundle plugin management
- Gruvbox and evening colorschemes
- Python indentation and whitespace highlighting
- YouCompleteMe code completion and definition navigation
- Syntastic and vim-flake8 syntax and style checking
- Line numbers, folding, and persistent undo levels

### Notes
This configuration includes YouCompleteMe, so it may need additional build dependencies on some operating systems. Make sure Vim is compiled with Python support before using YouCompleteMe.

### Links
- [Vundle GitHub Repository](https://github.com/VundleVim/Vundle.vim)
- [YouCompleteMe GitHub Repository](https://github.com/ycm-core/YouCompleteMe)
- [Gruvbox GitHub Repository](https://github.com/morhetz/gruvbox)

---

## My Docker Helper CLI

### Usages
1. Clone the repository and enter the repository directory.
2. Make the script executable:
```sh
chmod +x docker_commands.sh
```
3. Run the Docker helper CLI:
```sh
./docker_commands.sh
```

### Features
- Show running containers
- Show all containers
- Stop a running container
- Remove a container
- Show container data as JSON

### Notes
Docker must be running and your user must have permission to use the Docker CLI. The JSON view requires `jq` to format the Docker output.
