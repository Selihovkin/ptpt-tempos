# Caderno: наглядные конспекты PT-PT

Наглядные конспекты европейского португальского для русскоязычных:
семь времён глагола (Pretérito Mais-que-perfeito Composto, Pretérito Perfeito Simples, Pretérito Imperfeito, Pretérito Perfeito Composto,
Presente do Indicativo, Presente Contínuo, Futuro Próximo) то, как меняется род, и причастия.

Сайт: https://selihovkin.github.io/ptpt-tempos/

## Как устроено

```
index.html          главная: список тем
tempos/             все времена на одной шкале и листы-конспекты, по папке на время
genero/             как меняется род
participios/        причастия
se/                 частица se
sera-que/           Será que…?
me-te-lhe/          «дательный падеж» местоимений
discurso-indireto/  прямая и непрямая речь
condicional/        Condicional (раздел «Наклонения»)
pps/ pi/ … (в корне) переадресация со старых адресов на tempos/
assets/style.css    все стили
404.html            страница «не найдено»
```

Это обычные HTML-страницы, собирать ничего не нужно. При каждом изменении в ветке `main`
сайт публикуется заново (`.github/workflows/deploy.yml`), ход публикации виден на вкладке **Actions**.

У страниц времён есть переключатель «Кратко / Подробно». Выбор запоминается в браузере читателя.

Пока только светлая тема; тёмную добавим позже.
