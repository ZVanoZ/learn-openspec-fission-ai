# О проекте

Изучение методологии OpenSpec в связке с `npm install -g @fission-ai/openspec@latest`

## Ход работ (обратный хронологический порядок секций)

### Инициализация проекта

@TODO... 

### Установка OpenSpec на компьютер

1. Устанавливаем OpenSpec

```sh
npm install -g @fission-ai/openspec@latest 
```

2. Получаем информацию об установленном OpenSpec

<details>
<summary>...</summary>

* Расположение 
```sh
which openspec
```
```
/home/ivan/.nvm/versions/node/v26.1.0/bin/openspec
```

* Версия
```sh
openspec -V
```
```
2.4.2
```

* Помощь
```sh
openspec --help
```

* Список правил для агентов
```sh
ls -la ~/.agents/skills/
```
```
итого 36
drwxr-xr-x 9 ivan ivan 4096 дек 23 10:44 .
drwxr-xr-x 3 ivan ivan 4096 дек 23 10:44 ..
drwxr-xr-x 3 ivan ivan 4096 дек 23 10:44 openspec
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-apply-change
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-archive-change
drwxr-xr-x 3 ivan ivan 4096 дек 23 10:44 openspec-explore
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-propose
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-sync-specs
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-update-change
```

</details>


3. 