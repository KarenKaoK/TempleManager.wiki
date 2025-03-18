Welcome to the TempleManager wiki!

# Home 

# Installation

# Database Schema

# Features

- 支出管理 [feature/expense-management](https://github.com/KarenKaoK/TempleManager/wiki/Feature-expense%E2%80%90management)

- 收入管理 [feature/income-management](https://github.com/KarenKaoK/TempleManager/wiki/Feature-income%E2%80%90management)
- 使用者登入功能[feature/login-system](https://github.com/KarenKaoK/TempleManager/wiki/Feature-login%E2%80%90system)

# Testing

# Deployment

## 部署流程
1. python database/setup_db.py 
2. python database/init_data.py

# Knownissue

# Changelog

## **[0.1.2] - 2025-03-17**

- 合併 `feature/login-system`、`feature/income-management`、`feature/expense-management` 到 `dev`
- 進行 `dev` 整合測試，確保所有功能能夠正常運作

## **[0.1.1] - 2025-03-02**

進行專案重構，提升可維護性與測試覆蓋率

- 專案目錄調整
    - 將 `database/` 目錄內部結構調整，新增 `db_utils.py` 統一管理資料庫連線
    - `setup_db.py`、`init_data.py` 移動到 `database/` 目錄，與資料庫操作相關的文件整合
    - `config.py` 設置統一的 `DB_NAME` 變數，讓所有程式檔案統一調用
- 資料庫初始化與預設數據調整
    - `setup_db.py`：重新整理資料表建立邏輯，確保表結構一致性
    - `init_data.py`：初始化預設數據（使用者帳號 & 信眾身份）
- 測試覆蓋率提升
    - 新增 `tests/` 目錄，統一管理測試腳本
    - 撰寫測試：
        - `test_setup_db.py` 確保資料表建立正常
        - `test_init_data.py` 確保預設數據能正確插入
- 版本管理與 Git 優化
    - 調整 Git 版本管理策略
        - 確立 `Semantic Versioning`（0.1.x 版本為測試與開發調整）
        - 刪除無用的 branch，確保遠端與本地環境同步

## **[0.1.0] - 2025-03-01**
專案初始化，第一個 Alpha 版本
- 登入頁面
  - 支援管理員 / 會計 / 委員 / 工作人員
  - 登入時顯示使用者權限
  - 密碼加密存儲，避免明文存取

- [類別設定]收入項目建檔作業
  - 可新增 / 修改 / 刪除收入項目
  - 金額輸入限制為 整
  - 項目代號由使用者輸入，避免重複

- [類別設定]支出項目建檔作業
  - 可新增 / 修改 / 刪除支出項目
  - 金額輸入限制為整數
  - 項目代號由使用者輸入，避免重複

- [類別設定]信眾身份名稱設定
  - 可新增 / 修改 / 刪除身份名稱

- UI 選單設計
  - 主選單新增「類別設定」選項
  - 支援「收入項目」、「支出項目」、「信眾身份名稱設定」
  - 主要功能以彈跳視窗 方式顯示，避免畫面擁擠

