import requests
import time

WEBHOOK_URL = "https://discord.com/api/webhooks/1511391072155078776/2KIS3J1R8Ql-soOn6gn_KdaNybQEo_gfsNnBd4B_NusfijY43IMZ9SpCGmSU4QW3hFc7"

SEARCH_URL = (
    "https://www.vinted.ie/api/v2/catalog/items"
    "?search_text=nike+tech"
    "&price_to=15"
    "&order=newest_first"
)

seen = set()

while True:
    try:
        r = requests.get(SEARCH_URL)
        data = r.json()

        for item in data["items"]:
            item_id = item["id"]

            if item_id in seen:
                continue

            seen.add(item_id)

            title = item["title"]
            price = item["price"]["amount"]
            url = item["url"]

            requests.post(
                WEBHOOK_URL,
                json={
                    "content": f"🔥 New listing\n{title}\n€{price}\n{url}"
                }
            )

        time.sleep(30)

    except Exception as e:
        print(e)
        time.sleep(60)
