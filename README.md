import json
from pathlib import Path
from urllib.parse import urlparse

FILE = Path("bookmarks.json")

def load_bookmarks():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Could not load bookmarks.")
    return []

def save_bookmarks(bookmarks):
    FILE.write_text(
        json.dumps(bookmarks, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def valid_url(url):
    parsed = urlparse(url)
    return parsed.scheme in ("http", "https") and bool(parsed.netloc)

def add_bookmark(bookmarks):
    title = input("Website title: ").strip()
    url = input("Website URL: ").strip()
    category = input("Category: ").strip()

    if not title or not category or not valid_url(url):
        print("Enter a title, category, and valid HTTP/HTTPS URL.")
        return

    bookmarks.append({
        "title": title,
        "url": url,
        "category": category
    })

    save_bookmarks(bookmarks)
    print("Bookmark added successfully!")

def view_bookmarks(bookmarks):
    if not bookmarks:
        print("No bookmarks saved yet.")
        return

    print("\n--- All Bookmarks ---")

    for index, item in enumerate(bookmarks, start=1):
        print(f"\n{index}. {item['title']}")
        print(f"   URL: {item['url']}")
        print(f"   Category: {item['category']}")

def search_bookmarks(bookmarks):
    keyword = input("Search title, URL, or category: ").strip().lower()

    results = [
        item for item in bookmarks
        if keyword in item["title"].lower()
        or keyword in item["url"].lower()
        or keyword in item["category"].lower()
    ]

    if not results:
        print("No matching bookmarks found.")
        return

    print("\n--- Search Results ---")
    for item in results:
        print(f"{item['title']} - {item['url']} [{item['category']}]")

def show_categories(bookmarks):
    categories = sorted({
        item["category"] for item in bookmarks
    })

    if not categories:
        print("No categories available.")
        return

    print("\n--- Categories ---")
    for category in categories:
        count = sum(
            item["category"] == category for item in bookmarks
        )
        print(f"{category}: {count} bookmark(s)")

def update_bookmark(bookmarks):
    view_bookmarks(bookmarks)

    if not bookmarks:
        return

    try:
        number = int(input("\nBookmark number to update: "))

        if not 1 <= number <= len(bookmarks):
            print("Invalid number.")
            return

    except ValueError:
        print("Please enter a valid number.")
        return

    item = bookmarks[number - 1]

    title = input(f"New title [{item['title']}]: ").strip()
    url = input(f"New URL [{item['url']}]: ").strip()
    category = input(
        f"New category [{item['category']}]: "
    ).strip()

    if url and not valid_url(url):
        print("Invalid URL. No changes were saved.")
        return

    if title:
        item["title"] = title
    if url:
        item["url"] = url
    if category:
        item["category"] = category

    save_bookmarks(bookmarks)
    print("Bookmark updated successfully!")

def delete_bookmark(bookmarks):
    view_bookmarks(bookmarks)

    if not bookmarks:
        return

    try:
        number = int(input("\nBookmark number to delete: "))

        if 1 <= number <= len(bookmarks):
            removed = bookmarks.pop(number - 1)
            save_bookmarks(bookmarks)
            print(f"Deleted: {removed['title']}")
        else:
            print("Invalid number.")

    except ValueError:
        print("Please enter a valid number.")

def main():
    bookmarks = load_bookmarks()

    while True:
        print("\n=== Bookmark Manager ===")
        print("1. Add bookmark")
        print("2. View bookmarks")
        print("3. Search bookmarks")
        print("4. Show categories")
        print("5. Update bookmark")
        print("6. Delete bookmark")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_bookmark(bookmarks)
        elif choice == "2":
            view_bookmarks(bookmarks)
        elif choice == "3":
            search_bookmarks(bookmarks)
        elif choice == "4":
            show_categories(bookmarks)
        elif choice == "5":
            update_bookmark(bookmarks)
        elif choice == "6":
            delete_bookmark(bookmarks)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
