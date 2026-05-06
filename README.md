# Brainy Module for WHMCS — Патч PHP 8 совместимости

## Что изменилось по сравнению с оригинальным модулем

### Проблема
В оригинальном модуле функция `api_send()` при ошибке соединения (curl) возвращала строку вида:
```
"Connection Error: 7 - Failed to connect..."
```
В PHP 8.x (WHMCS 9.x) обращение к строке как к массиву (`$res["code"]`) вызывает фатальную ошибку:
```
TypeError: Cannot access offset of type string on string
```
На PHP 7.x (WHMCS 8.x и ниже) этот код работал без ошибок.

---

### Что добавили

В файл `brainy.php` после каждого вызова `api_send()` добавлена защитная проверка (9 мест):

```php
if(!is_array($res)){
    $res = ['code' => 999999, 'mess' => is_string($res) ? $res : 'Unknown error'];
}
```

Это гарантирует что `$res` всегда массив. Если API вернул строку с ошибкой — она попадёт в поле `mess` и отобразится в интерфейсе WHMCS как читаемое сообщение об ошибке вместо падения модуля.

---

### Затронутые функции

| Функция | Действие |
|---|---|
| `brainy_CreateAccount` | 2 вызова api_send — оба защищены |
| `brainy_SuspendAccount` | защищён |
| `brainy_UnsuspendAccount` | защищён |
| `brainy_TerminateAccount` | защищён |
| `brainy_ChangePassword` | защищён |
| `brainy_ChangePackage` | защищён |
| `brainy_TestConnection` | защищён |
| `brainy_buttonSuspsites` | защищён |
| `brainy_buttonUnsuspsites` | защищён |

---

### Совместимость

| Версия | PHP | Статус |
|---|---|---|
| WHMCS 9.x | PHP 8.x | ✅ Работает после патча |
| WHMCS 8.x | PHP 7.x | ✅ Обратно совместимо |

Остальные файлы модуля (`api.php`, шаблоны, языковые файлы, CSS) не изменялись.
