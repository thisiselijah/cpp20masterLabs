# C++20 進階實作 

## 實驗 (Lab) 大綱設計

### 第 1 章：The Basics

* **Lab 1: 系統硬體狀態監控器 (System Tools)**
* **語法與特性**：基礎型別、迴圈、指標與參考、`auto`、`constexpr`。
* **內容**：讀取虛擬檔案系統（如 `/proc/cpuinfo`），建立結構化的資料抽象層，並計算與輸出當前系統負載狀態。
* **測資與測試程式**：提供多種極端情況的模擬 `/proc` 檔案。測試程式會執行解析，驗證結果正確性並確保無未初始化的記憶體存取。

### 第 2 章：User-Defined Types

* **Lab 2: 張量形狀描述器 (Deep Learning)**
* **語法與特性**：`struct`、`class`、`enum class`、`union` / `std::variant`。
* **內容**：實作深度學習中的 `TensorShape` 類別，支援動態維度處理，並利用強型別列舉 (`enum class`) 安全地管理不同的記憶體佈局 (如 NCHW, NHWC)。
* **測資與測試程式**：給定不同維度與佈局的轉換請求，測試程式嚴格檢查 Stride (步長) 計算與邊界邏輯是否正確。

### 第 3 章：Modularity

* **Lab 3: 模組化矩陣運算庫 (System Tools / Math)**
* **語法與特性**：C++20 Modules (`export module`, `import`)、Namespaces、Structured Binding。
* **內容**：完全棄用傳統標頭檔，以 C++20 模組建立一個矩陣運算庫。實作結構化綁定 (Structured Binding) 來優雅地回傳多重結果（如 SVD 分解的特徵值與特徵向量）。
* **測資與測試程式**：輸入大型矩陣資料集，測試程式驗證模組介面隔離性，並確認編譯期能否正確隱藏內部實作細節。

### 第 4 章：Error Handling

* **Lab 4: 高可靠度網路 Socket 封裝 (OS)**
* **語法與特性**：Exceptions, RAII, `noexcept`, `static_assert`。
* **內容**：利用 RAII 封裝系統底層的 Socket 資源，自訂例外類別處理斷線與超時，並透過 `static_assert` 確保編譯期泛型參數的型別安全。
* **測資與測試程式**：透過 Mock 機制模擬網路異常與中斷呼叫。測試程式將驗證例外拋出時，底層 File Descriptor 是否依賴解構子正確釋放而無洩漏。

### 第 5 章：Classes

* **Lab 5: 虛擬檔案系統 (VFS) 介面設計 (OS)**
* **語法與特性**：Abstract Types, Virtual Functions, Class Hierarchies, `override`, `dynamic_cast`。
* **內容**：設計抽象類別 `Node`，並衍生出 `File`、`Directory` 等類別。設計多型操作介面以支援遞迴目錄走訪及掛載行為。
* **測資與測試程式**：構建複雜的巢狀虛擬目錄樹測資。測試程式要求尋找特定節點，並測試多型轉型 (`dynamic_cast`) 與虛擬解構子的級聯釋放正確性。

### 第 6 章：Essential Operations

* **Lab 6: 神經網路專用記憶體池 (Deep Learning)**
* **語法與特性**：Move semantics, Copy operations, Operator Overloading, Rule of Five。
* **內容**：實作專為巨量張量設計的 `ArenaAllocator`。嚴格定義移動建構子與賦值運算子以達成零拷貝 (Zero-copy) 權重轉移，並多載配置運算子。
* **測資與測試程式**：執行高頻率創建與銷毀 Tensor 的基準測資。測試程式監測深拷貝與移動語意的觸發次數，確保滿足 O(1) 移動時間複雜度的要求。

### 第 7 章：Templates

* **Lab 7: 泛型靜態計算圖 (Deep Learning)**
* **語法與特性**：Function/Class Templates, Variadic Templates, Fold Expressions。
* **內容**：實作可接受任意維度與資料型別的 `Tensor<T, N>`，並透過可變參數樣板與折疊表達式，在編譯期展開多維度卷積與啟動函數的前向傳播連結。
* **測資與測試程式**：實例化包含浮點與量化 (`int8_t`) 型別的節點網路。測試程式驗證編譯期拓撲生成的正確性。

### 第 8 章：Concepts and Generic Programming

* **Lab 8: 計算圖節點約束引擎 (Deep Learning)**
* **語法與特性**：C++20 Concepts, `requires` clauses。
* **內容**：基於 Lab 7 的計算圖，定義 `Differentiable` 與 `TensorLike` 等 Concepts。約束傳入網路的每一層必須支援反向傳播所需的梯度介面與純量乘法。
* **測資與測試程式**：混入無效的類別（如未定義 `operator+` 的型別）作為測資。編譯測試檔預期精準觸發特定的 Concept 不滿足錯誤，確保執行期前的絕對型別安全。

### 第 9 章：Library Overview

* **Lab 9: 系統狀態快照封裝器 (System Tools)**
* **語法與特性**：C++ 標準函式庫基礎運用、環境變數存取。
* **內容**：整合不同的標準庫組件擷取執行緒狀態與系統參數，將狀態包裝成標準化的內部類別並產生純文字快照。
* **測資與測試程式**：注入模擬的作業系統狀態參數，測試程式檢查封裝器輸出的抽象資料結構是否精確對應。

### 第 10 章：Strings and Regular Expressions

* **Lab 10: 核心系統日誌異常分析 (OS)**
* **語法與特性**：`std::string_view`, `std::regex`。
* **內容**：開發極低記憶體佔用的分析工具，全面利用 `string_view` 解析龐大文本以避免配置成本，結合正規表達式精準萃取 Kernel Panic 或 OOM 的呼叫疊代 (Call stack) 特徵。
* **測資與測試程式**：載入 GB 級別的模擬 Linux syslog 檔案，測試程式驗證正規表達式匹配的正確性，同時監控記憶體消耗上限以確認 `string_view` 的效益。

### 第 11 章：Input and Output

* **Lab 11: 深度學習權重二進位序列化 (Deep Learning)**
* **語法與特性**：File Streams (`ifstream`/`ofstream`), Stream Formatting, Binary I/O, `<format>`。
* **內容**：實作自訂的二進位模型權重讀寫器，處理 Endianness 轉換。並使用 C++20 `<format>` 匯出具備對齊排版的權重分佈摘要報告。
* **測資與測試程式**：產生包含邊界值（如 `NaN`、極小浮點數、稀疏矩陣）的二進位假權重檔，測試程式進行反序列化並執行 Bitwise 比對。

### 第 12 章：Containers

* **Lab 12: 作業系統分頁 LRU 快取模擬器 (OS)**
* **語法與特性**：`std::unordered_map`, `std::list`, `std::vector`。
* **內容**：以 $O(1)$ 時間複雜度實作分頁替換演算法 (LRU)。利用 `list` 管理存取順序，`unordered_map` 作為映射與快取查詢核心。
* **測資與測試程式**：載入巨量記憶體存取位址的二進位追蹤檔 (Trace file)，測試程式驗證 Cache Hit Ratio (命中率) 是否與理論值完全一致。

### 第 13 章：Algorithms

* **Lab 13: 排程器任務優先權重整 (OS)**
* **語法與特性**：Standard Algorithms (如 `std::sort`, `std::lower_bound`), Parallel Algorithms (`std::execution::par`)。
* **內容**：管理系統的任務就緒佇列，實作多條件排序（依據 CPU 佔用、飢餓時間），並套用平行演算法加速大型佇列的重排與搜尋操作。
* **測資與測試程式**：生成百萬級別的任務結構陣列，測試程式會檢驗平行排序正確性，並計算相對於循序演算法的加速比 (Speedup)。

### 第 14 章：Ranges

* **Lab 14: 影像資料增強惰性管線 (Deep Learning)**
* **語法與特性**：C++20 `<ranges>` (Views, Pipelines, Generators)。
* **內容**：將龐大的影像批次視為無限序列，以惰性求值建立資料管線 (`pipeline |`)：過濾失效資料 (`filter`)、套用張量正規化 (`transform`) 並抓取有效 Batch (`take`)。
* **測資與測試程式**：提供包含雜訊與無效格式的影像張量測資，測試程式確保「僅有被真正終端存取的元素觸發運算」，藉此驗證效能瓶頸的最佳化。

### 第 15 章：Pointers and Containers

* **Lab 15: 任務相依性 DAG 管理器 (System Tools)**
* **語法與特性**：`std::unique_ptr`, `std::shared_ptr`, `std::span`。
* **內容**：以 `shared_ptr` 管理有向無環圖 (DAG) 中具備多重依賴的任務節點，並利用 `span` 在節點間安全且零拷貝地傳遞記憶體緩衝區資料。
* **測資與測試程式**：提供描述不同依賴深度的拓撲設定檔。測試程式需驗證排程執行順序，並嚴密監控執行結束後是否因循環參照造成記憶體洩漏。

### 第 16 章：Utilities

* **Lab 16: 模型推論效能剖析器 (System Tools)**
* **語法與特性**：`<chrono>`, `std::variant`, `std::optional`, `std::any`。
* **內容**：量測各神經網路層的前向傳播耗時。若遇無效配置則回傳 `std::optional<Error>`，各層不同的硬體客製化參數 (如 CUDA 串流或 CPU 快取設定) 則以 `std::variant` 儲存。
* **測資與測試程式**：定義具備隨機延遲的虛擬網路層測資，測試程式驗證 `<chrono>` 量測的微秒級誤差，並檢查對 `variant` 進行安全存取時的邊界行為。

### 第 17 章：Numerics

* **Lab 17: 自動微分核心數值運算 (Deep Learning)**
* **語法與特性**：`<valarray>`, `<numeric>` (如 `std::transform_reduce`), Mathematical Constants。
* **內容**：為深度學習建構張量運算基底。深度利用 `<valarray>` 切片操作，並以平行化數值演算法加速矩陣內積與廣播 (Broadcast) 機制。
* **測資與測試程式**：給定隨機初始化的權重矩陣與目標函數，測試程式透過數值梯度檢查 (Numerical Gradient Check) 驗證解析推導梯度的精確度。

### 第 18 章：Concurrency

* **Lab 18: 非同步推論伺服器引擎 (OS / Deep Learning)**
* **語法與特性**：Threads, Mutexes, Locks, `std::future`, C++20 Coroutines (`co_await`, `co_return`)。
* **內容**：實作可處理高併發神經網路推論請求的背景引擎。利用協程處理 Socket I/O 等等待阻塞，並設計底層執行緒池 (Thread Pool) 專門處理 CPU 密集的張量運算。
* **測資與測試程式**：模擬客戶端同時發送上萬個推論請求。測試程式需驗證伺服器的極限吞吐量 (Throughput)，並強制開啟 Thread Sanitizer 確認全域無 Deadlock 或 Data Race。

