Welcome to the TempleManager wiki!

# Home 

# Installation

# Database Schema

# Features

# Testing

# Deployment

## 部署流程
1. python database/setup_db.py 
2. python database/init_data.py

# Knownissue

# Changelog

## **[0.1.0] - 2025-03-01**
專案初始化，第一個 Alpha 版本
### 主要功能開發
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

