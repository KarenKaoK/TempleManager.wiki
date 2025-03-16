# Feature: 登入系統 (feature/login-system)

### 一、功能策略
**目標**：開發一個寺廟管理系統的帳號登入功能，支援多種角色，確保安全性與使用流程流暢。

### 二、功能介紹
- 使用 **帳號 / 密碼** 登入
- 提供 **密碼加密儲存 (bcrypt)**
- 配合 **SQLite** 存儲使用者資料
- 登入成功後顯示 **使用者角色**
- 使用 **PyQt5** 建構 GUI 登入介面

### 三、流程與產出
| 階段 | 功能 | 產出 |
|------|------|------|
| **開發** | 建立 `feature/login-system` 分支 | `login.py`, `login_ui.py` |
| **測試** | 執行單元測試 | `pytest tests/test_login.py` |
| **添加到 dev** | 合併到 `dev` | 將 `feature/login-system` 合併至 `dev` |
| **依照相關功能** | 確保測試過關 | 測試成功後 PR |

### 四、主要程式檔

#### 1. `login.py` (登入功能)
- 檢查使用者資料
- **bcrypt** 驗證密碼
- 將登入者資料傳遞給 **MainWindow**

#### 2. `login_ui.py` (登入 UI)
- **PyQt5** 設計控件
- 密碼隱藏動作
- 相關按鈕互動

#### 3. `main.py` (主畫面)
- 顯示 **登入者資料**
- 使用 PyQt5 設計桌面 GUI

#### 4. `setup_db.py` (資料庫設定)
- 初始化 SQLite
- 创建 **users** 表格
- 預設帳號加密儲存
