# Simulador PER · Симулятор экзамена PER

## Español

Simulador de examen para el título **PER (Patrón de Embarcaciones de Recreo)**, pensado para móvil. Funciona en el navegador y se puede instalar como app (PWA); una vez cargado funciona sin conexión.

**Qué incluye**
- **Examen completo**: 41 preguntas con el reparto oficial por unidad temática (RD 875/2014, anexo II), 1 h 30 min. La corrección se da al final (máx. 13 errores, 5 en RIPA y 2 en balizamiento). El examen en curso se guarda si recargas la página o cambias de app.
- **Práctica por tema**: corrección inmediata y **explicación** de cada respuesta.
- **Repasar fallos**: vuelve a las preguntas que has fallado.
- Modo oscuro automático. Sin preguntas de carta náutica (necesitan la carta).

**Cómo se obtuvieron los datos**
- Preguntas de exámenes oficiales publicados por el Instituto Andaluz del Deporte (Andalucía), el Govern de les Illes Balears (CAIB) y el Gobierno Vasco (Euskadi).
- Respuestas tomadas de las plantillas de respuestas oficiales (IAD) y de los PDF de CAIB y Euskadi. Las explicaciones están redactadas aparte como ayuda de estudio.
- Se han eliminado duplicados y las preguntas que requieren carta o figura.

**Manual en ruso**: [uchebnik_PER.pdf](uchebnik_PER.pdf), con los términos españoles entre paréntesis.

**Aviso**: material de estudio **no oficial**. Pueden quedar errores. Prevalecen siempre las fuentes oficiales (RD 875/2014, convocatorias de cada comunidad autónoma).

**Publicar en GitHub Pages**: sube el contenido de esta carpeta a un repositorio y activa Pages (rama principal, carpeta raíz). Todas las rutas son relativas, así que funciona en `https://usuario.github.io/repositorio/`. El archivo `.nojekyll` evita el procesado de Jekyll. Al actualizar `index.html`, el service worker cambia de versión de caché automáticamente (se regenera con `simulador/build_web.py`).

## Русский

Симулятор экзамена на титул **PER (Patrón de Embarcaciones de Recreo)**, рассчитан на смартфон. Работает в браузере, ставится как приложение (PWA) и после первой загрузки работает без интернета.

**Что есть**
- **Полный экзамен**: 41 вопрос по официальному распределению тем (RD 875/2014, приложение II), 1 ч 30 мин. Оценка в конце (не больше 13 ошибок, 5 по COLREG и 2 по буям). Идущий экзамен сохраняется при перезагрузке страницы или переключении приложения.
- **Практика по темам**: ответ проверяется сразу и показывается **объяснение**.
- **Повтор ошибок**: вопросы, на которых вы ошибались.
- Тёмная тема подстраивается автоматически. Вопросов по карте нет (нужна сама карта).

**Откуда данные**
- Вопросы из официальных экзаменов: Instituto Andaluz del Deporte (Андалусия), Govern de les Illes Balears (CAIB) и Gobierno Vasco (Euskadi).
- Ответы из официальных таблиц ответов (IAD) и из PDF CAIB и Euskadi. Объяснения написаны отдельно как учебная подсказка.
- Убраны дубликаты и вопросы, которым нужна карта или рисунок.

**Учебник на русском**: [uchebnik_PER.pdf](uchebnik_PER.pdf), испанские термины в скобках.

**Важно**: это **неофициальное** учебное пособие, ошибки возможны. Всегда приоритет у официальных источников (RD 875/2014, объявления каждой автономии).

**Публикация на GitHub Pages**: загрузите содержимое этой папки в репозиторий и включите Pages (основная ветка, корень). Все пути относительные, поэтому сайт работает по адресу `https://пользователь.github.io/репозиторий/`. Файл `.nojekyll` отключает обработку Jekyll. При изменении `index.html` версия кэша service worker меняется автоматически (сайт пересобирается скриптом `simulador/build_web.py`).
