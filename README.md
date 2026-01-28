# dotfiles

## Встановити chezmoi
```bash
brew install chezmoi
```

## Ініціалізувати та застосувати dotfiles з цього репозиторію
```bash
chezmoi init --apply https://github.com/yulia-hl/dotfiles.git
```

## Перезапустити термінал / перезавантажити конфіг
```bash
source ~/.zshrc
```

## Перевірити, що все застосувалося
```bash
chezmoi status
```
