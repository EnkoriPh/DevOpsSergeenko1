[← К оглавлению](../../README.md)

# Задание 2.2

## Тема

Напишите на Python скрипт, который читает из файла link.txt адреса сайтом и проверяет их доступность, выводя результат своей работы в файл report.txt формате: адрес -> статус (Ok, Error). 

## Паспорт работы

| Параметр | Значение |
| --- | --- |
| Дисциплина | DevOps |
| Формат отчёта | Markdown |
| Выполнил | Сергеенко К.С |
| Группа | 3315д |
| Преподаватель | Ушаков А. А. |
| Год | 2026 |

## Готовый код:
~~~
import requests
import time
from urllib.parse import urlparse

def read_urls_from_file(filename):
    """Читает URL-адреса из файла"""
    urls = []
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            for line in file:
                url = line.strip()
                if url and not url.startswith('#'):  # Пропускаем пустые строки и комментарии
                    # Добавляем http:// если протокол не указан
                    if not urlparse(url).scheme:
                        url = 'http://' + url
                    urls.append(url)
        return urls
    except FileNotFoundError:
        print(f"Ошибка: Файл {filename} не найден!")
        return []

def check_url(url, timeout=5):
    """Проверяет доступность URL-адреса"""
    try:
        response = requests.get(url, timeout=timeout, allow_redirects=True)
        if response.status_code == 200:
            return "Ok"
        else:
            return f"Error (HTTP {response.status_code})"
    except requests.exceptions.ConnectionError:
        return "Error (Connection refused)"
    except requests.exceptions.Timeout:
        return "Error (Timeout)"
    except requests.exceptions.SSLError:
        return "Error (SSL error)"
    except requests.exceptions.RequestException as e:
        return f"Error ({str(e)})"

def write_report(filename, results):
    """Записывает результаты в файл отчета"""
    try:
        with open(filename, 'w', encoding='utf-8') as file:
            for url, status in results:
                file.write(f"{url} -> {status}\n")
        print(f"Отчет сохранен в файл {filename}")
    except IOError as e:
        print(f"Ошибка записи в файл: {e}")

def main():
    # Создаем тестовый файл link.txt с произвольными адресами
    test_urls = [
        "https://www.google.com",
        "https://www.yandex.ru",
        "https://www.github.com",
        "https://www.python.org",
        "http://example.com",
        "https://www.nonexistent-site-1234567.ru",
        "https://www.wikipedia.org",
        "http://localhost:9999"  # Несуществующий локальный сервер
    ]
    
    with open('link.txt', 'w', encoding='utf-8') as f:
        for url in test_urls:
            f.write(url + '\n')
    
    print("Создан файл link.txt с тестовыми адресами")
    print("Начинается проверка доступности сайтов...")
    print("-" * 50)
    
    # Читаем URL-адреса из файла
    urls = read_urls_from_file('link.txt')
    
    if not urls:
        print("Нет URL-адресов для проверки")
        return
    
    results = []
    total = len(urls)
    
    # Проверяем каждый URL
    for i, url in enumerate(urls, 1):
        print(f"Проверка {i}/{total}: {url}")
        status = check_url(url)
        results.append((url, status))
        print(f"Результат: {status}")
        print("-" * 30)
        time.sleep(0.5)  # Небольшая задержка между запросами
    
    # Записываем результаты в отчет
    write_report('report.txt', results)
    
    # Выводим статистику
    ok_count = sum(1 for _, status in results if status == "Ok")
    error_count = total - ok_count
    print("\n" + "=" * 50)
    print(f"Проверка завершена!")
    print(f"Всего проверено: {total}")
    print(f"Доступно: {ok_count}")
    print(f"Недоступно: {error_count}")
    print("=" * 50)

if __name__ == "__main__":
    main()
