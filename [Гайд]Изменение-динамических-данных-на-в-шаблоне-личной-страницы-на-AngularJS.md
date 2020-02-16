# Изменение списка разделов на главной странице

Список разделов хранится в файле topics/topics.json. Данный файл представляет из себя json-массив, элементы которого описывают отдельные разделы.

```json
[
    {
        "id": 1,
        "title": "UML Use Case",
        "description": "Диаграмма прецедента",
        "preview": "img/use-case-diagram.png"
    },
    {
        "id": 2,
        "title": "UML Class",
        "description": "Диаграмма классов",
        "preview": "img/class-diagram.png"
    }
]
```

Как можно заметить, каждый элемент состоит из следующих полей:

* id - идентификатор раздела
* title - заголовок
* description - краткое описание
* preview - ссылка на картинку-превью

Чтобы добавить новый раздел, достаточно добавить новый элемент в этот массив со всеми необходимыми полями:

```json
[
    {
        "id": 1,
        "title": "UML Use Case",
        "description": "Диаграмма прецедента",
        "preview": "img/use-case-diagram.png"
    },
    {
        "id": 2,
        "title": "UML Class",
        "description": "Диаграмма классов",
        "preview": "img/class-diagram.png"
    },
    {
        "id": 3,
        "title": "Новый раздел",
        "description": "Описание нового раздела",
        "preview": "img/new-diagram.png"
    }
]
```

В качестве `preview` можно указывать ссылку на картинку, находящуюся в папке `img` проекта или ссылку на любую картинку в сети, например `https://img.youtube.com/vi/dQw4w9WgXcQ/1.jpg`