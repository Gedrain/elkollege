![elkollege — чёрная бабочка над раскрытой книгой и летящими страницами](.github/cover.webp)

<a name="elkollege"></a>**Электростальский колледж** · Неофициальная версия сайта

[Открыть сайт](https://gedrain.github.io/elkollege/)  ·  [Абитуриентам](https://gedrain.github.io/elkollege/abitur/)  ·  [Студентам](https://gedrain.github.io/elkollege/studentu/)  ·  [Новости](https://gedrain.github.io/elkollege/news/)

Я собрал в одном месте условия поступления, материалы для студентов и новости колледжа. Для главной страницы сделал интерактивную 3D-сцену на Three.js.

За актуальными правилами приёма и документами обращайся к [официальному сайту колледжа](https://elkollege.ru/).

<details>
<summary>Локальный запуск</summary>

Из корня репозитория запусти сервер с помощью Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Открой [главную страницу](http://127.0.0.1:8000/). Сборка не требуется.

Код [3D-сцены](assets/js/scene3d.js), [навигации](assets/js/main.js) и [поискового индекса](assets/js/search-index.js) лежит в `assets/js/`.

</details>

---

<a name="the-way-back"></a>
<details>
<summary>SQL · The way back</summary>

Start at the admissions ranking page. This miniature map uses paths from the college site. Follow the breadcrumbs until the page has no parent.

```sql
WITH RECURSIVE pages(path, parent, label) AS (
  VALUES ('/', NULL, 'Home'),
         ('/abitur/', '/', 'Admissions'),
         ('/abitur/rejting-abiturientov/', '/abitur/', 'Applicant rankings'),
         ('/studentu/', '/', 'Student resources')
), route(path, parent, label) AS (
  SELECT * FROM pages WHERE path = '/abitur/rejting-abiturientov/'
  UNION ALL
  SELECT p.* FROM pages AS p JOIN route AS r ON p.path = r.parent
)
SELECT 5 AS fragment, lower(label) AS word
FROM route WHERE parent IS NULL;
```

This standalone SQLite query returns one of five fragments. The [visitor register](https://github.com/Gedrain/GedRain#the-visitor-register) explains how to assemble them.

</details>
