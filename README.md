# Editorial Photo Editor
Скопируйте папку в `.agents/skills/editorial-photo-editor` внутри проекта Codex. Откройте проект и попросите: «Примени editorial-photo-editor к этому черновику: …». Разрешите веб-доступ, если среда его запрашивает. Дополнительные API-ключи не нужны при наличии встроенного поиска. HTML сам не запускает ИИ и не ищет фотографии.

## Формат данных для gallery.html
В элементе `photo-data` разместить JSON следующей структуры (пустой массив означает отсутствие результатов):
```json
{"summary":"","limitations":"","concepts":[{"title":"","reason":"","queries":[""],"photos":[{"title":"","source":"","url":"","preview":"","author":"","date":"","place":"","originalCaption":"","people":"","rights":"","verification":"","evidence":[{"label":"","url":""}],"captions":[""],"recommended":false}]}]}
```
Превью — только проверенный HTTPS URL. Ссылки на поиск можно указать в queries текстом. Шаблон пустой, без фиктивных результатов. Для каждого нового материала Codex создаёт новый HTML-отчёт. Работа поиска зависит от среды Codex и доступности источников.
