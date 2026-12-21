# SMB

*Windows file sharing*

Общие папки и принтеры в сети.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | TCP 445 | MS-SMB2 (Microsoft) |

## Как проходит обмен

1. Порт 445 (Port 445)
2. Согласование (Negotiate)
3. Вызов NTLM (NTLM Challenge)
4. Ответ NTLM (NTLM Response)
5. Подключение папки (Connect a Share)
6. Открытие файла (Open the File)
7. Чтение (Read It)
8. Закрытие файла (Close the File)

## Связи

- [TCP](tcp.md)

[← К оглавлению](../README.md)
