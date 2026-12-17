Данный репозиторий предназначан быть в ~/.config у пользователя.
установка:
```bash
cd ~/.config
cp -a ~/.config ~/.config.bak
git init
```
|Для тебя (левого)|Для меня|
|-----------------|--------|
|`git remote add origin git@github.com:Jamchitogrito/dotconfig.git`|`git remote add origin https://github.com/Jamchitogrito/dotconfig.git`|

```bash
git fetch origin
git checkout -f main
git pull
```
и для обновлений просто повторять последнюю команду :)

