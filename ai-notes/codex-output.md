以下假設每個攤商只屬於一個場次，可有多個分類；`id` 跨所有場次唯一且保持不變，供收藏使用。

### 1. 資料結構建議

```json
{
  "sessions": [
    {
      "id": "day-1",
      "label": "12/13（日）",
      "vendors": [
        {
          "id": "vendor-001",
          "name": "暖暖手作",
          "categories": ["手作", "飾品"],
          "description": "手工製作的節日飾品。",
          "location": "A-01",
          "image": "images/vendor-001.jpg",
          "links": [
            { "label": "Instagram", "url": "https://example.com" }
          ]
        }
      ]
    }
  ]
}
```

建議必要欄位為 `id`、`name`、`categories`；其餘欄位可選。圖片和連結缺漏時隱藏對應元素。

### 2. 關鍵函式與邊界情況

| 函式 | 職責與注意事項 |
|---|---|
| `setSession(id)` | 切換場次後更新列表；確認分類和搜尋條件是否保留。 |
| `filterVendors()` | 綜合場次、分類、關鍵字；搜尋先 `trim()`，大小寫不敏感。無結果顯示提示與清除篩選按鈕。 |
| `openModal(vendor)` / `closeModal()` | 開啟時記住觸發元素、將焦點移入 modal；限制 Tab 焦點在 modal 內；支援 Escape 關閉，關閉後還原焦點。背景不可操作。 |
| `drawRandom(vendors, category)` | 從符合條件的攤商抽取；候選為空時顯示提示，不執行抽選。 |
| `toggleFavorite(id)` | 收藏以穩定 ID 儲存；處理讀寫失敗、資料格式損壞與已不存在的攤商。 |
| `copyShareText()` | 從有效收藏產生純文字；空收藏顯示提示。Clipboard API 失敗時提供可選取文字。 |

動態文字請用 `textContent` 寫入 DOM；外部連結只接受可信的 `https:` 網址。

### 3. 手機 CSS 檢查清單

- 設定 viewport；以 `min-width: 0`、`max-width: 100%` 和 `overflow-wrap: anywhere` 防止長文字及網址撐破版面。
- 卡片用單欄起步，較寬時再切多欄；圖片設定比例與 `object-fit: cover`。
- Tabs、chips 可橫向捲動或換行，不讓整頁產生水平捲動。
- 按鈕與 chips 保留足夠觸控範圍及間距；文字、焦點狀態和對比清楚。
- Modal 設定 `max-height: 100dvh` 並允許內部捲動；考慮安全區域與手機鍵盤。
- 在 320px 寬、文字放大及橫向手機畫面下檢查；避免固定高度截斷內容。

### 4. 隨機抽攤與收藏範例

傳入上方資料中的 `vendors` 陣列；收藏儲存失敗時，仍可在目前頁面暫時使用。

```js
const STORAGE_KEY = "market-favorites-v1";

function loadFavorites() {
  try {
    const data = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
    return new Set(
      Array.isArray(data) ? data.filter(id => typeof id === "string") : []
    );
  } catch {
    return new Set();
  }
}

const favorites = loadFavorites();

function toggleFavorite(id) {
  if (favorites.has(id)) {
    favorites.delete(id);
  } else {
    favorites.add(id);
  }

  let saved = true;
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify([...favorites]));
  } catch {
    saved = false;
  }

  return { isFavorite: favorites.has(id), saved };
}

// category 為空字串時抽所有攤商
function drawRandom(vendors, category = "") {
  const candidates = vendors.filter(
    vendor => !category || vendor.categories.includes(category)
  );

  if (candidates.length === 0) return null;
  return candidates[Math.floor(Math.random() * candidates.length)];
}

// 使用方式
// const vendor = drawRandom(currentSession.vendors, selectedCategory);
// if (!vendor) showMessage("沒有符合條件的攤商");
// else openModal(vendor);

// const result = toggleFavorite(vendor.id);
// if (!result.saved) showMessage("無法儲存收藏，本次瀏覽仍可使用");
```
