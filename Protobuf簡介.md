# Protocol Buffers (Protobuf)

## 📘 簡介  
**Protocol Buffers（簡稱 Protobuf）** 是 Google 開發的一種 **語言中立、平台中立**、可擴展的資料序列化機制。  
它可以將結構化資料定義後，轉換為體積小、速度快的二進位格式，用於網路傳輸或資料儲存。  
相較於 JSON 或 XML，Protobuf 的效能更高且支援自動產生多語言的程式碼。  

官方網站：<https://protobuf.dev>

---

## 🚀 為什麼使用 Protobuf
- **資料體積小、速度快**：採用二進位格式，比文字格式（如 JSON、XML）更節省空間與處理時間。  
- **跨語言支援**：同一份 `.proto` 檔案可自動生成多種語言（C++、Python、Go、Java 等）程式碼。  
- **良好的版本相容性**：支援「前向」與「後向」相容，允許在不破壞舊版本的情況下新增欄位。  
- **結構清晰可擴充**：可使用巢狀訊息（nested message）、列舉（enum）、map、oneof 等複雜結構。  

---

## 💡 使用情境
- 微服務（microservices）之間的 RPC 通訊。  
- 客戶端與伺服器之間的資料交換。  
- 儲存跨語言系統可共用的結構化資料。  
- 需要高效能與低延遲的應用，如 IoT、遊戲伺服器、AI 模型通訊等。  

---

## ⚙️ 快速入門

### 1️⃣ 建立 `.proto` 檔案  
定義資料結構，例如：
```proto
syntax = "proto3";

message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;
}
```
這表示一個 `Person` 訊息，擁有三個欄位：`name`、`id` 和 `email`。

---

### 2️⃣ 使用 `protoc` 編譯  
安裝 Protocol Buffers 編譯器後，可使用以下命令產生對應語言的程式碼：
```bash
protoc --java_out=. person.proto
```
此範例會產生可在 Java 中使用的 `Person` 類別。

---

### 3️⃣ 程式中使用  
以 Java 為例：
```java
Person john = Person.newBuilder()
    .setName("John Doe")
    .setId(1234)
    .setEmail("jdoe@example.com")
    .build();

// 序列化為二進位資料
byte[] data = john.toByteArray();

// 從二進位資料反序列化
Person parsed = Person.parseFrom(data);
```

---

## 🔍 語法重點

| 元素 | 說明 |
|------|------|
| `syntax = "proto3";` | 指定使用 proto3 語法版本。 |
| `message` | 定義一個訊息（類似結構體或類別）。 |
| `type name = number;` | 欄位定義方式，例如 `string name = 1;`。 |
| 欄位編號（number） | 必須唯一，且不可隨意修改，否則會影響相容性。 |
| 進階結構 | 支援 `enum`、`map<key, value>`、`oneof`、巢狀訊息等。 |

---

## ⚠️ 注意事項
- Protobuf 序列化後是二進位格式，**不可讀**，需依據相同的 `.proto` 定義來解析。  
- 不建議用於超大型資料（數百 MB 以上），更適合中小型訊息傳輸。  
- 若需要人類可讀格式（如設定檔），仍建議使用 JSON。  
- 刪除欄位時請使用 `reserved` 關鍵字保留欄位編號，避免未來衝突。  

---

## 💎 最佳實踐
- 預先規劃欄位編號（tag number），避免未來重用造成相容性問題。  
- 常用欄位可使用 1–15 範圍的欄位編號（節省編碼空間）。  
- 使用 `reserved` 或 `deprecated` 來標記不再使用的欄位。  
- 維持 `.proto` 結構的穩定性，以確保多語言系統正常溝通。  

---

## 📚 參考資料
- 官方文件（Overview）：<https://protobuf.dev/overview/>  
- 語法指南（Proto3）：<https://protobuf.dev/programming-guides/proto3/>  
- GitHub 專案：<https://github.com/protocolbuffers/protobuf>  
- 教學文章（Postman Blog）：<https://blog.postman.com/what-is-protobuf/>  
