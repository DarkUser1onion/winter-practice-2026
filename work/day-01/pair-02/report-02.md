# РПО · День 01 · Пара 02 · UTM-метки

**Ссылка Telegram**  
https://example.com/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK**  
https://example.com/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

## Что сохранилось при переходе и как устранили потерю источника

При переходе по ссылке из Telegram и VK в URL сохраняются UTM-метки `utm_source`, `utm_medium`, `utm_campaign`. Источник определялся по `utm_source`; при его отсутствии/поломке строка попадала в `missing.png`, после нормализации — в `source.png`.

Потерю источника устранили нормализацией ссылок в `fixed.csv`:

| Строка | Было | Стало | Что исправлено |
|---|---|---|---|
| A | `?utm_source=Telegram&utm_medium=social&utm_campaign=winter_post` | `?utm_source=telegram&...` | регистр значения `utm_source` приведён к нижнему |
| B | `?utm_sorce=vk&utm_medium=social&utm_campaign=winter_post` | `?utm_source=vk&...` | опечатка в имени параметра (`utm_sorce` → `utm_source`) |
| C | `#utm_source=telegram&utm_medium=social&utm_campaign=winter_post` | `?utm_source=telegram&...` | параметры ушли во фрагмент (`#`) - заменено на `?`, иначе до сервера не доходят |
| D | `?utm_source=vkutm_medium=social&utm_campaign=winter_post` | `?utm_source=vk&utm_medium=social&...` | потерян разделитель `&` между `utm_source` и `utm_medium` |
| E | `?utm_source=telegram&utm_medium=social&utm_campaign=winter__post` | `?utm_source=telegram&utm_medium=social&utm_campaign=winter_post` | двойное подчёркивание в `utm_campaign` |
| F | `?utm_source=vk&utm_source=telegram&utm_medium=social&utm_campaign=winter_post` | `?utm_source=telegram&utm_medium=social&utm_campaign=winter_post` | дублирующийся `utm_source` - оставлен один (см. примечание) |

Приложения - `fixed.csv`, `source.png`, `missing.png`.