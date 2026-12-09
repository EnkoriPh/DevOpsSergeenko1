# Задание 2.4
## Паспорт работы

Напишите скрипт, который обходит web-страницы по списку адресов, который хранится в файле link.txt, и проверяет изменилась ли они с последнего обхода. Отчет о результатах обхода сохраняется в файле report.txt

| Параметр | Значение |
| --- | --- |
| Дисциплина | DevOps |
| Формат отчёта | Markdown |
| Выполнил | Сергеенко К.С |
| Группа | 3315д |
| Преподаватель | Ушаков А. А. |
| Год | 2026 |

##Готовый код:
~~~
import hashlib
import json
import time

import requests

LINKS_FILE = "link.txt"
HASHES_FILE = "hashes.json"
REPORT_FILE = "report.txt"
DELAY = 1  # пауза между запросами, сек

HEADERS = {"User-Agent": "PageChangeChecker/1.0"}


def check_pages():
    # 1. Читаем список ссылок
    try:
        with open(LINKS_FILE, encoding="utf-8") as f:
            links = [ln.strip() for ln in f if ln.strip() and not ln.startswith("#")]
    except FileNotFoundError:
        print(f"Файл {LINKS_FILE} не найден")
        return

    # 2. Загружаем старые хеши (если файла нет — пустой словарь)
    try:
        with open(HASHES_FILE, encoding="utf-8") as f:
            old_hashes = json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):
        old_hashes = {}

    new_hashes = {}
    report = []

    # 3. Обходим страницы
    for url in links:
        try:
            r = requests.get(url, headers=HEADERS, timeout=10)
            r.raise_for_status()

            h = hashlib.sha256(r.content).hexdigest()
            new_hashes[url] = h

            if url not in old_hashes:
                report.append(f"[NEW]     {url}")
            elif old_hashes[url] != h:
                report.append(f"[CHANGED] {url}")
            else:
                report.append(f"[OK]      {url}")

        except Exception as e:
            report.append(f"[ERROR]   {url} — {e}")
            # сохраняем старый хеш, чтобы не потерять историю
            if url in old_hashes:
                new_hashes[url] = old_hashes[url]

        time.sleep(DELAY)

    # 4. Сохраняем хеши и отчёт
    with open(HASHES_FILE, "w", encoding="utf-8") as f:
        json.dump(new_hashes, f, indent=2, ensure_ascii=False)

    with open(REPORT_FILE, "w", encoding="utf-8") as f:
        f.write("\n".join(report))

    print(f"Готово. Отчёт: {REPORT_FILE}")


if __name__ == "__main__":
    check_pages()

a = int(input('Enter 1st number: '))
b = int(input('Enter 2nd number: '))

print(f'Sum of {a} and {b} is {sum(a, b)}')

~~~
