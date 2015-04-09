Сделать новую диаграмку просто.

Сначала нужно установить python 2.7, скачать можно отсюда: https://www.python.org/downloads/ . Далее действовать по шагам:

1. Скачать себе все файлики из https://github.com/toshic/lapcharts (кнопка Download ZIP справа).
2. Зайти на mylaps.com и найти там нужную гонку. Например, я хочу построить диаграмку финала А тим баттла, результаты которого лежат вот тут: http://mylaps.com/en/classification/3411906 . Из этого адреса нужны цифры, стоящие в самом конце, в нашем случае это 3411906.
3. Запустить скрипт конвертации: 
`python convert.py 3411906 > team_battle_final_a.json`
Как видно, тут указано число из пункта 2, а результат сохранится в файлик team_battle_final_a.json .
4. Открыть в любом текстовом редакторе файлик index.html, который скачали в пункте 1. На 22 строке поменять weekly_rimo_20150407.json на наш team_battle_final_a.json (вот тут подсвечена строка: https://github.com/toshic/lapcharts/blob/gh-pages/index.html#L22 ).
5. Залить index.html, team_battle_final_a.json и lap-chart.js на сервер, открыть в браузере.
6. Можно наслаждаться картинкой.