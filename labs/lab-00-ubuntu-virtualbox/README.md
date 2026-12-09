# Лабораторная работа №1
## Паспорт работы

| Параметр | Значение |
| --- | --- |
| Дисциплина | DevOps |
| Формат отчёта | Markdown |
| Выполнил | Сергеенко К.С |
| Группа | 3315д |
| Преподаватель | Ушаков А. А. |
| Год | 2026 |

## 1. Какие библиотеки используются в скрипте?

### `re` (Regular Expressions)
**Назначение:** Работа с регулярными выражениями для поиска и извлечения данных из текста.

**Функции в скрипте:**
- `re.findall(pattern, string)` — находит все совпадения с шаблоном в строке и возвращает список найденных подстрок.

### `collections.Counter`
**Назначение:** Предоставляет специализированные контейнерные типы данных.

**Функции в скрипте:**
- `Counter(ips)` — создаёт словарь, где ключи — это IP-адреса, а значения — количество их вхождений в списке.
- `.items()` — возвращает пары (ключ, значение) для итерации.

### `requests`
**Назначение:** Выполнение HTTP-запросов к веб-серверам и API.

**Функции в скрипте:**
- `requests.post(url, json=data)` — отправляет POST-запрос с JSON-данными на указанный URL.

## 2. Какое окружение нужно обеспечить

Для работы скрипта необходимо:

1. Python 3.x, установленный в системе.
2. Установленные библиотеки:
   ```bash
   pip install requests
   Файл логов Nginx должен существовать по пути /var/log/nginx/access.log и быть доступен для чтения (нужны права root или пользователя с доступом к логам).

Telegram Bot:

Создать бота через @BotFather в Telegram.
Получить токен бота.
Узнать свой chat_id (можно через @userinfobot).
Права доступа к файлу логов (если запускать не от root, нужно добавить пользователя в группу adm или изменить права на файл).
Интернет-соединение для отправки запросов в Telegram API.

## 3. Модифицированный скрипт
Модифицированный скрипт для анализа типичного лога веб-сервера (например, beget):

```import re
from collections import Counter
import requests
from datetime import datetime
import os

# Конфигурация
LOG_FILE = "access.log"  # Локальный файл лога для тестирования
TELEGRAM_TOKEN = "YOUR_BOT_TOKEN"  # Замените на реальный токен
CHAT_ID = "YOUR_CHAT_ID"           # Замените на реальный chat_id


def analyze_log(log_file):
    """Анализирует лог-файл на предмет подозрительной активности."""
    suspicious_ips = {}
    stats = {
        "total_requests": 0,
        "unique_ips": 0,
        "errors_404": 0,
        "errors_500": 0
    }

    try:
        with open(log_file, "r", encoding='utf-8', errors='ignore') as f:
            log_content = f.readlines()
    except FileNotFoundError:
        print(f"Ошибка: файл {log_file} не найден")
        return None, None
    except PermissionError:
        print(f"Ошибка: нет прав для чтения файла {log_file}")
        return None, None

    # Паттерны для поиска
    ip_pattern = r'(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})'
    status_pattern = r' (\d{3}) '
    url_pattern = r'(:GET|POST|PUT|DELETE|HEAD|OPTIONS) ([\^]+)'

    # Анализ каждой строки лога
    ip_status_count = {}
    for line in log_content:
        # Ищем IP адрес
        ip_match = re.search(ip_pattern, line)
        # Ищем статус код
        status_match = re.search(status_pattern, line)
        # Ищем URL
        url_match = re.search(url_pattern, line)

        if ip_match and status_match:
            ip = ip_match.group(1)
            status = status_match.group(1)
            url = url_match.group(1) if url_match else "unknown"

            # Общая статистика
            stats["total_requests"] += 1
            if status == "404":
                stats["errors_404"] += 1
            elif status == "500":
                stats["errors_500"] += 1

            # Счётчик по IP и статусу
            if ip not in ip_status_count:
                ip_status_count[ip] = Counter()
            ip_status_count[ip][status] += 1

    stats["unique_ips"] = len(ip_status_count)

    # Поиск подозрительных IP (более 50 ошибок 404)
    for ip, statuses in ip_status_count.items():
        if statuses.get("404", 0) > 50:
            suspicious_ips[ip] = statuses.get("404", 0)

    return suspicious_ips, stats


def send_telegram_alert(message):
    """Отправляет сообщение в Telegram."""
    if TELEGRAM_TOKEN == "YOUR_BOT_TOKEN" or CHAT_ID == "YOUR_CHAT_ID":
        print("Telegram credentials не настроены. Сообщение не отправлено:")
        print(message)
        return False

    url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
    payload = {
        "chat_id": CHAT_ID,
        "text": message,
        "parse_mode": "HTML"
    }

    try:
        response = requests.post(url, json=payload, timeout=10)
        response.raise_for_status()
        print(f"Сообщение отправлено в Telegram: {response.status_code}")
        return True
    except requests.exceptions.RequestException as e:
        print(f"Ошибка отправки в Telegram: {e}")
        return False


def generate_sample_log():
    """Генерирует тестовый лог-файл для демонстрации."""
    sample_log = """192.168.1.100 - - [10/Oct/2023:13:55:36 +0300] "GET /index.html HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.101 - - [10/Oct/2023:13:56:36 +0300] "GET /admin HTTP/1.1" 404 512 "-" "curl/7.68.0"
192.168.1.101 - - [10/Oct/2023:13:57:36 +0300] "GET /admin/login HTTP/1.1" 404 512 "-" "curl/7.68.0"
192.168.1.101 - - [10/Oct/2023:13:58:36 +0300] "GET /wp-admin HTTP/1.1" 404 512 "-" "curl/7.68.0"
192.168.1.102 - - [10/Oct/2023:13:59:36 +0300] "GET /about HTTP/1.1" 200 2048 "-" "Mozilla/5.0"
192.168.1.103 - - [10/Oct/2023:14:00:36 +0300] "GET /test HTTP/1.1" 500 1024 "-" "Mozilla/5.0"
203.0.113.5 - - [10/Oct/2023:14:01:36 +0300] "GET /config.php HTTP/1.1" 404 512 "-" "nmap"
203.0.113.5 - - [10/Oct/2023:14:02:36 +0300] "GET /.env HTTP/1.1" 404 512 "-" "nmap"
203.0.113.5 - - [10/Oct/2023:14:03:36 +0300] "GET /phpinfo.php HTTP/1.1" 404 512 "-" "nmap"
"""
    with open(LOG_FILE, "w") as f:
        f.write(sample_log)
    print(f"Создан тестовый лог-файл: {LOG_FILE}")


def main():
    """Основная функция."""
    print("=== Анализатор логов Nginx ===\n")

    # Проверяем наличие файла, если нет — создаём тестовый
    if not os.path.exists(LOG_FILE):
        print("Лог-файл не найден. Создаю тестовый пример...")
        generate_sample_log()

    print(f"Анализирую файл: {LOG_FILE}\n")

    # Анализируем лог
    suspicious_ips, stats = analyze_log(LOG_FILE)

    if stats:
        print("=== Статистика ===")
        print(f"Всего запросов: {stats['total_requests']}")
        print(f"Уникальных IP: {stats['unique_ips']}")
        print(f"Ошибок 404: {stats['errors_404']}")
        print(f"Ошибок 500: {stats['errors_500']}")
        print()

        # Отправляем предупреждения
        if suspicious_ips:
            print("=== Подозрительная активность ===")
            for ip, count in suspicious_ips.items():
                message = (
                    f"Обнаружена подозрительная активность!\n"
                    f"IP: {ip}\n"
                    f"Ошибок 404: {count}\n"
                    f"Время: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}"
                )
                print(message)
                send_telegram_alert(message)
        else:
            print("Подозрительной активности не обнаружено.")

        # Отправляем информационное сообщение
        if stats:
            info_message = (
                f"Анализ логов завершён\n"
                f"Всего запросов: {stats['total_requests']}\n"
                f"Ошибок 404: {stats['errors_404']}\n"
                f"Подозрительных IP: 0"
            )
            send_telegram_alert(info_message)


if __name__ == "__main__":
    main()
```
