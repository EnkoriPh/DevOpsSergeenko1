# Задание 2.3
## Паспорт работы

Напишите скрипт, который парсит некую страницу сайта и находит на ней текущий курс валюты.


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
import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin, urlparse
import time
import csv

BASE_URL = "https://altapress.ru"
DOMAIN = urlparse(BASE_URL).netloc
HEADERS = {"User-Agent": "Mozilla/5.0 (compatible; MyCrawler/1.0)"}
DELAY = 1.0  # вежливая задержка между запросами

visited = set()
results = []

def fetch(url):
    try:
        r = requests.get(url, headers=HEADERS, timeout=10)
        r.raise_for_status()
        return r.text
    except requests.RequestException as e:
        print(f"[ERR] {url}: {e}")
        return None

def parse(html, url):
    soup = BeautifulSoup(html, "lxml")

    # ==== ЗДЕСЬ МЕНЯЕШЬ ПОД СВОЮ ЗАДАЧУ ====
    title = soup.find("h1")
    title = title.get_text(strip=True) if title else None

    price = soup.select_one(".price")
    price = price.get_text(strip=True) if price else None

    results.append({"url": url, "title": title, "price": price})
    # =======================================

    # Собираем внутренние ссылки
    links = []
    for a in soup.find_all("a", href=True):
        full = urljoin(url, a["href"])
        if urlparse(full).netloc == DOMAIN and full not in visited:
            links.append(full)
    return links

def crawl(start_url, max_pages=50):
    queue = [start_url]
    while queue and len(visited) < max_pages:
        url = queue.pop(0)
        if url in visited:
            continue
        visited.add(url)
        print(f"[{len(visited)}] {url}")

        html = fetch(url)
        if html:
            new_links = parse(html, url)
            queue.extend(new_links)
        time.sleep(DELAY)

if __name__ == "__main__":
    crawl(BASE_URL, max_pages=20)

    with open("data.csv", "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["url", "title", "price"])
        writer.writeheader()
        writer.writerows(results)
    print(f"Сохранено: {len(results)} записей")
~~~
