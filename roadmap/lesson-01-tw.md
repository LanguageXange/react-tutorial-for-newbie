# 🎓 工作坊：從 JavaScript 邁向 React

## 1. 核心大局觀：What, Why, and How?

| 特性 | Vanilla JS / jQuery | React.js |
| :--- | :--- | :--- |
| **開發方式** | **命令式 (Imperative):** 手動尋找並更改 DOM 元素。 | **聲明式 (Declarative):** 更新資料，React 自動更新 UI。 |
| **渲染機制** | 通常是多頁面 (MPA) 或手動更新 DOM。 | **用戶端渲染 (CSR):** 由 JS 在瀏覽器中構建 UI。 |
| **DOM 處理** | **真實 DOM:** 直接操作（頻繁操作會變慢）。 | **虛擬 DOM (Virtual DOM):** 快速的「草稿」階段。 |

### 為什麼使用 React?
* **可預測性 (Predictability):** UI 永遠與你的資料（State）保持同步。
* **速度 (Speed):** 虛擬 DOM 確保網頁只會更新真正有變動的部分。
* **可複用性 (Reusable):** 寫好一次「組件」，就能隨處重複使用。

---

## 2. 深入解析：虛擬 DOM（藍圖概念）

在原生 JS 中，**真實 DOM** 就像一棟實體建築。如果你想換一扇窗戶，你必須拆掉牆壁並更換它。
React 使用 **虛擬 DOM**，它是真實 DOM 的輕量級副本（JavaScript 物件）。

**運作原理：**
1. **渲染 (Render):** 當狀態（State）改變時，React 創建一棵新的虛擬 DOM 樹。
2. **比對 (Diffing):** React 將新樹與舊樹進行比較，找出具體差異。
3. **修補 (Patch):** React 只將更改的部分（例如：一行文字）更新到真實 DOM。

---

## 3. 專案架構：進入點 (Entry Point)

React 採用 **單頁應用程式 (SPA)** 架構。

* **`index.html`**: 唯一的 HTML 殼。
    ```html
    <div id="root"></div> 
    ```
* **`App.jsx`**: 根組件，所有 UI 邏輯的起點。
* **注入 (Injection)**: `main.jsx` 會執行 `createRoot(document.getElementById('root')).render(<App />)`。

---

## 4. 程式碼對照：計數器 (Counter)

### jQuery 方式 (命令式)
```javascript
let count = 0;
$('#btn').on('click', function() {
  count++;                       
  $('#display').text(count);      
});
```

### React 方式 (聲明式)
```js
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); 

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Add</button>
    </div>
  );
}
```

## 5. 核心概念定義
* Props: 傳遞到組件的參數，單向向下且為唯讀。
* useState: 組件內部的「記憶」。改變它會觸發重新渲染。
* useEffect: 處理「副作用」，如 API 請求或計時器。
* 狀態管理: 使用 Context API 或 Redux 跨組件共享資料。
* 組件 (Component): 回傳 JSX 的 JS 函式。名稱必須大寫開頭。

## 6. 學習路線圖 (Roadmap)
* 階段 1：JS 基礎 – 箭頭函式、解構賦值、.map()。
* 階段 2：UI 構建 – JSX 語法、Props 。
* 階段 3：邏輯與 Hooks – 精通 useState 與 useEffect。
* 階段 4：全域狀態 – Context API 與 Redux Toolkit。
* 階段 5：工具鏈 – 使用 Npm, Webpack Vite ...etc。

   



