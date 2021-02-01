For ohmyzsh this should do the trick, assuming that you already have oh-my-zsh installed, in which case $ZSH should point to your oh-my-zsh installation directory.

    mkdir -p $ZSH/custom/plugins/gibo/
    ln -s /path/to/gibo-completion.zsh $ZSH/custom/plugins/gibo/gibo.plugin.zsh


Alternatively add this zplug to your .zshrc

```sh
zplug "simonwhitaker/gibo", use:'shell-completions/gibo-completion.zsh', as:plugin #verify
```