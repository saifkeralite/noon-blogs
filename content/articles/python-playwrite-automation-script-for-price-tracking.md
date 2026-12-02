

From what I've seen, commercial deal-alert and price-tracking SaaS tools routinely charge $10 to $30 a month just for sub-hour polling (e.g., running a stock-checking script every 20 minutes). While general-purpose AI (LLMs) can provide broad product comparisons, they do not perform real-time, location-specific inventory checks. They often struggle to fetch real-time inventory data for same-day curbside pickup at local retail stores because of a few limitations: first, they rely on cached national catalog feeds; second, they aren't able to access the discount figures stored inside in-cart pricing or loyalty programs like Target Circle and My Best Buy.

If you constantly watch for price drops or restocks on a GPU, LEGO set, espresso machine, or console for GTA—items that sell out fast and pop back into stock for local pickup—you don't need another subscription. Just write a couple of lines in a Python program and let your computer check it for you.


#### **BeautifulSoup and requests: Not a big deal—just a quick heads-up.**

Feel free to skip this section if you already know how these techniques are used on coding platforms.

![Price Drop Web scraping](../../images/price-drop/Pastedimage20261202004624.png)

Scraping a product page used to be as simple as calling `requests.get(url)` and parsing the HTML with BeautifulSoup. Modern retail platforms (Best Buy, Target, and Walmart) don't work that way anymore.

You’re probably already familiar with SSG, SSR, and CSR. They power modern storefronts, enabling faster product loads and real-time price updates. Because of this architecture, an initial HTTP response often looks like an empty shell with placeholders that fill in dynamically on the client side. As a result, combining `BeautifulSoup` with `requests` is insufficient for extracting this data.

#### Power of Playwrite

Using Playwright, you can launch a headless Chromium browser instance that waits for the page—and its DOM, as you probably know—to finish rendering before you query the UI.

##### **Quick Setup**

**First, set up a project directory and a virtual environment:**

```
mkdir deal-tracker && cd deal-tracker 
python3 -m venv .venv 
source .venv/bin/activate pip install playwright requests playwright install chromium
```


**Next, set up your Discord webhook configuration.**

For free, instant push notifications on your phone and desktop, Discord is a great choice—meaning you won't need any other notification service.

**Here’s how to set it up in Discord:**

Step 1: Open Discord and create a private server.


![Discord Profile](../../images/price-drop/Discord.png)


Step 2: Open **Server Settings** and go to **Integrations**.


![Integrations](../../images/price-drop/Discord-settings.png)


Step 3: Create a new webhook, give it a name, and copy the webhook URL.


![Web hooks](../../images/price-drop/Discord3.png)


![Web hooks](../../images/price-drop/Discord41.png)



Keep that URL handy—you’ll pass it into the script later via the `DISCORD_WEBHOOK_URL` environment variable.

##### Finding the Right DOM Element in the Storefront

Storefronts change their class names and IDs frequently—often to discourage scraping or security probes—so you’ll need to target a stable element first, such as a reliable parent container or element.

Inspect the main price element on a product page—it might be a `<div>`, a `<span>`, or whatever element the storefront uses. Sometimes you’ll spot a dedicated attribute like `<div data-test="product-price"></div>`, which lets you target `data-test="product-price"` directly.


**Use this code to start tracking price drops. In the script, you’ll see it’s already set up to watch for Grand Theft Auto VI – PlayStation 5 (Code in Box, Playable 11/19/26), Rockstar Games PS5 Video Game Console: Grand Theft Auto V, and plenty more.**

```

import asyncio
import logging
import os
import random
import re
import sqlite3
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Optional

import requests
from playwright.async_api import (
    Page,
    async_playwright,
    TimeoutError as PlaywrightTimeoutError,
)

# ==========================================
# CONFIGURATION
# ==========================================

DB_PATH = "deals_test.db"
WEBHOOK_URL = os.getenv("DISCORD_WEBHOOK_URL", "")

# Supported currencies: USD, EUR and GCC
CURRENCIES = {
    "USD": {"symbol": "$", "patterns": [r"US\$", r"\$"]},
    "EUR": {"symbol": "€", "patterns": [r"€", r"EUR"]},
    "AED": {"symbol": "د.إ", "patterns": [r"AED", r"د\.إ"]},
    "SAR": {"symbol": "ر.س", "patterns": [r"SAR", r"ر\.س"]},
    "QAR": {"symbol": "ر.ق", "patterns": [r"QAR", r"ر\.ق"]},
    "KWD": {"symbol": "د.ك", "patterns": [r"KWD", r"د\.ك"]},
    "BHD": {"symbol": "د.ب", "patterns": [r"BHD", r"د\.ب"]},
    "OMR": {"symbol": "ر.ع", "patterns": [r"OMR", r"ر\.ع"]},
    "INR": {"symbol": "₹","patterns": [r"₹", r"Rs\.?", r"INR"]
},
}

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
)

logger = logging.getLogger("deal-tracker")


# ==========================================
# PRODUCT WATCHLIST
# ==========================================

@dataclass(frozen=True)
class WatchItem:
    name: str
    retailer: str
    url: str
    target_price: float
    currency: str


WATCHLIST = [
  WatchItem(
    name="PowerA FUSION Pro Wireless Gaming Controller",
    retailer="Amazon India",
    url="https://www.amazon.in/dp/B0H6X8VNQC",
    target_price=523423000.00,  # Example target; change this
    currency="INR",
),

    # Example Amazon UAE:
    # WatchItem(
    #     name="Amazon UAE Product",
    #     retailer="Amazon UAE",
    #     url="https://www.amazon.ae/dp/YOUR_ASIN",
    #     target_price=799.00,
    #     currency="AED",
    # ),
]


# ==========================================
# DATABASE
# ==========================================

def init_db():
    conn = sqlite3.connect(DB_PATH)

    conn.execute("""
        CREATE TABLE IF NOT EXISTS item_state (
            url TEXT PRIMARY KEY,
            name TEXT NOT NULL,
            retailer TEXT NOT NULL,
            target_price REAL NOT NULL,
            currency TEXT NOT NULL,
            last_alerted_price REAL
        )
    """)

    conn.execute("""
        CREATE TABLE IF NOT EXISTS price_history (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            url TEXT NOT NULL,
            price REAL NOT NULL,
            in_stock INTEGER,
            checked_at TEXT NOT NULL
        )
    """)

    conn.commit()
    return conn


def register_item(conn, item):
    conn.execute("""
        INSERT INTO item_state (
            url, name, retailer, target_price, currency
        )
        VALUES (?, ?, ?, ?, ?)
        ON CONFLICT(url) DO UPDATE SET
            name = excluded.name,
            retailer = excluded.retailer,
            target_price = excluded.target_price,
            currency = excluded.currency
    """, (
        item.url,
        item.name,
        item.retailer,
        item.target_price,
        item.currency,
    ))

    conn.commit()


def get_last_alerted_price(conn, url):
    row = conn.execute("""
        SELECT last_alerted_price
        FROM item_state
        WHERE url = ?
    """, (url,)).fetchone()

    return row[0] if row else None


def get_previous_price(conn, url):
    row = conn.execute("""
        SELECT price
        FROM price_history
        WHERE url = ?
        ORDER BY id DESC
        LIMIT 1
    """, (url,)).fetchone()

    return row[0] if row else None


def get_lowest_price(conn, url):
    row = conn.execute("""
        SELECT MIN(price)
        FROM price_history
        WHERE url = ?
    """, (url,)).fetchone()

    return row[0] if row else None


def save_price(conn, item, price, in_stock):
    conn.execute("""
        INSERT INTO price_history (
            url, price, in_stock, checked_at
        )
        VALUES (?, ?, ?, ?)
    """, (
        item.url,
        price,
        None if in_stock is None else int(in_stock),
        datetime.now(timezone.utc).isoformat(),
    ))

    conn.commit()


def record_alert(conn, url, price):
    conn.execute("""
        UPDATE item_state
        SET last_alerted_price = ?
        WHERE url = ?
    """, (price, url))

    conn.commit()


# ==========================================
# PRICE PARSER
# ==========================================

def normalize_amount(value, currency):
    value = value.replace(" ", "")

    if "," in value and "." in value:
        # European format: 1.234,56
        if value.rfind(",") > value.rfind("."):
            value = value.replace(".", "").replace(",", ".")
        else:
            # US format: 1,234.56
            value = value.replace(",", "")

    elif "," in value:
        if currency == "EUR":
            value = value.replace(".", "").replace(",", ".")
        else:
            value = value.replace(",", "")

    return value


def parse_price(raw_text: Optional[str], currency: str):
    if not raw_text or currency not in CURRENCIES:
        return None

    text = raw_text.replace("\xa0", " ").strip()

    patterns = CURRENCIES[currency]["patterns"]

    for symbol in patterns:
        pattern = (
            rf"(?:{symbol}\s*"
            rf"([\d.,]+)"
            rf"|([\d.,]+)\s*{symbol})"
        )

        match = re.search(pattern, text, re.IGNORECASE)

        if match:
            value = match.group(1) or match.group(2)

            try:
                price = float(normalize_amount(value, currency))

                if price > 0:
                    return price

            except ValueError:
                return None

    return None


# ==========================================
# AMAZON PRICE EXTRACTION
# ==========================================
PRICE_SELECTORS = [
    "#corePriceDisplay_desktop_feature_div",
    "#corePrice_feature_div",
    ".priceToPay",
    ".apexPriceToPay",
    ".a-price",
    ".a-offscreen",
    "#priceblock_dealprice",
    "#priceblock_ourprice",
]


async def extract_price(page: Page, currency: str):
    print("\n========== AMAZON PRICE DEBUG ==========")

    for selector in PRICE_SELECTORS:
        try:
            elements = page.locator(selector)
            count = await elements.count()

            print(f"\nSelector: {selector} | Found: {count}")

            for i in range(min(count, 5)):
                element = elements.nth(i)

                visible = await element.is_visible()

                print(f"  Element {i} | Visible: {visible}")

                if not visible:
                    continue

                raw_text = await element.inner_text()

                print("  RAW TEXT:", repr(raw_text))

                price = parse_price(raw_text, currency)

                print("  PARSED:", price)

                if price is not None:
                    print("  >>> PRICE FOUND <<<")
                    return raw_text, price

        except Exception as exc:
            print(f"  ERROR: {exc}")

    print("\nNO PRICE FOUND")

    await page.screenshot(
        path="amazon_debug.png",
        full_page=True
    )

    with open("amazon_debug.html", "w", encoding="utf-8") as f:
        f.write(await page.content())

    print("Screenshot saved: amazon_debug.png")
    print("HTML saved: amazon_debug.html")

    print("========================================")

    return None, None


# ==========================================
# STOCK CHECK
# ==========================================

async def check_stock(page: Page):

    # First check Amazon availability text.
    try:
        availability = page.locator("#availability").first

        if await availability.count() > 0:
            text = (await availability.inner_text()).lower()

            unavailable = [
                "currently unavailable",
                "out of stock",
                "temporarily out of stock",
                "no featured offers available",
            ]

            if any(word in text for word in unavailable):
                return False

            available = [
                "in stock",
                "only",
                "usually ships",
            ]

            if any(word in text for word in available):
                return True

    except Exception:
        pass

    # Check purchase buttons.
    for selector in [
        "#add-to-cart-button",
        "#buy-now-button",
    ]:
        try:
            button = page.locator(selector).first

            if await button.count() > 0:
                if await button.is_visible():
                    if await button.is_enabled():
                        return True

        except Exception:
            continue

    # Unknown is not the same as out of stock.
    return None


# ==========================================
# DISCORD NOTIFICATION
# ==========================================

def send_discord_alert(
    item,
    price,
    previous_price,
    lowest_price,
):

    if not WEBHOOK_URL:
        logger.warning("Discord webhook not configured.")
        return False

    symbol = CURRENCIES[item.currency]["symbol"]

    previous = (
        f"{symbol}{previous_price:,.2f}"
        if previous_price is not None else "N/A"
    )

    lowest = (
        f"{symbol}{lowest_price:,.2f}"
        if lowest_price is not None else "N/A"
    )

    content = (
        f"🔥 **DEAL ALERT - {item.retailer}**\n\n"
        f"**{item.name}**\n"
        f"Current price: **{symbol}{price:,.2f}**\n"
        f"Target price: {symbol}{item.target_price:,.2f}\n"
        f"Previous price: {previous}\n"
        f"Lowest recorded: {lowest}\n\n"
        f"🛒 {item.url}"
    )

    try:
        response = requests.post(
            WEBHOOK_URL,
            json={"content": content},
            timeout=15,
        )

        response.raise_for_status()
        return True

    except requests.RequestException as exc:
        logger.error("Discord error: %s", exc)
        return False


# ==========================================
# MAIN PRODUCT CHECK
# ==========================================

async def check_item(page, conn, item):

    logger.info("Checking: %s", item.name)

    if item.currency not in CURRENCIES:
        logger.error("Unsupported currency: %s", item.currency)
        return

    register_item(conn, item)

    try:
        response = await page.goto(
            item.url,
            wait_until="domcontentloaded",
            timeout=60000,
        )

        if response and response.status >= 400:
            logger.warning("HTTP status: %s", response.status)
            return

        await asyncio.sleep(random.uniform(3, 6))

        title = await page.title()

        # Detect common Amazon CAPTCHA pages.
        page_content = (await page.locator("body").inner_text()).lower()

        if (
            "robot check" in title.lower()
            or "enter the characters you see below" in page_content
            or "captcha" in title.lower()
        ):
            logger.warning("Amazon CAPTCHA detected.")
            return

        raw_price, current_price = await extract_price(
            page,
            item.currency,
        )

        in_stock = await check_stock(page)

        print("\n" + "=" * 45)
        print("PRODUCT:", item.name)
        print("PAGE TITLE:", title)
        print("RAW PRICE:", raw_price)
        print("PARSED PRICE:", current_price)
        print("CURRENCY:", item.currency)
        print("IN STOCK:", in_stock)
        print("=" * 45 + "\n")

        if current_price is None:
            logger.warning("Could not extract product price.")
            return

        # Avoid obviously suspicious prices.
        if current_price > item.target_price * 100:
            logger.warning("Suspicious price. Skipping.")
            return

        previous_price = get_previous_price(conn, item.url)

        # Save observed price and stock status.
        save_price(conn, item, current_price, in_stock)

        lowest_price = get_lowest_price(conn, item.url)

        logger.info(
            "Price: %s%s | Target: %s%s",
            CURRENCIES[item.currency]["symbol"],
            current_price,
            CURRENCIES[item.currency]["symbol"],
            item.target_price,
        )

        # Only alert when stock is confirmed.
        if in_stock is not True:
            logger.info("Skipping alert: availability not confirmed.")
            return

        if current_price > item.target_price:
            logger.info("Price is above target.")
            return

        last_alert = get_last_alerted_price(conn, item.url)

        # Avoid duplicate notifications.
        if last_alert is not None and current_price >= last_alert:
            logger.info("Already alerted at this price or lower.")
            return

        sent = await asyncio.to_thread(
            send_discord_alert,
            item,
            current_price,
            previous_price,
            lowest_price,
        )

        if sent:
            record_alert(conn, item.url, current_price)
            logger.info("Discord alert successfully sent.")

    except PlaywrightTimeoutError:
        logger.error("Page loading or price extraction timed out.")

    except Exception:
        logger.exception("Product check failed.")


# ==========================================
# APPLICATION ENTRY POINT
# ==========================================

async def run_test():

    if not WATCHLIST:
        logger.error("Your watchlist is empty.")
        return

    conn = init_db()

    try:
        async with async_playwright() as p:

            browser = await p.chromium.launch(
                headless=True,
                args=["--no-sandbox"],
            )

            try:
                context = await browser.new_context(
                    locale="en-US",
                    timezone_id="America/New_York",
                )

                page = await context.new_page()

                for item in WATCHLIST:
                    await check_item(page, conn, item)
                    await asyncio.sleep(random.uniform(4, 9))

            finally:
                await browser.close()

    finally:
        conn.close()


if __name__ == "__main__":
    asyncio.run(run_test())

```



**Step 1: Set the currency variable in your code to match the exact format shown below:**

![Currencies](../../images/price-drop/Pastedimage20261202114756.png)


**Step 2: Paste your webhook URL here**:

![Discord Webhook URL](../../images/price-drop/Pasted image 20261202114926.png)


**Step 3: Update your watchlist here**:

If you want to track multiple items, add them using the same format shown below:

![Watch list](../../images/price-drop/Pastedimage20261202115104.png)


**Step 4: Use the exact storefront class names**

Class names can vary from site to site, so make sure you grab the right one for your target page.


![Class names](../../images/price-drop/Pastedimage20261202115354.png)


Done! Now you can use any terminal  to run the Python script every 20 minutes, and you’ll get notified the moment a price drop matches your parameters.

Here’s an example `cron` command you can use (this one runs every 30 minutes and logs the output to a file):

*/30 * * * * cd /path/to/deal-tracker && /path/to/deal-tracker/.venv/bin/python tracker.py >> /path/to/deal-tracker/tracker.log 2>&1

### Final output

![Output](../../images/price-drop/Pastedimage20261202120147.png)


Hopefully, you've got a solid handle on the concept and the codebase now. Over to you—start tracking those price drops and snagging deals within your budget!