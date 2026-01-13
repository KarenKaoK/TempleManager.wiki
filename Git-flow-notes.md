
# Git flow notes 

1. 從 dev 開 feature/* 分支開發
2. feature/* 開發完成 → merge 回 dev
3. dev 穩定後 → 切 release/x.y.z
4. 在 release/x.y.z 上做測試 / 修 bug（只做修正，不加新功能）
5.測試 OK → 把 release/x.y.z merge 到 main（正式上線版）
6. main 再 merge 回 dev