# Git Branch 常用指令整理

## 查詢分支

| 功能 | 指令 | 備註 |
|------|------|------|
| 查看本地分支 | `git branch` | 當前分支前會有 `*` 標記 |
| 查看所有分支（本地 + 遠端） | `git branch -a` | 預設會使用分頁器，畫面可按 `q` 離開 |
| 顯示分支對應遠端狀態 | `git branch -vv` | 可看出本地分支是否已對應不到遠端（例如 `[gone]`） |
| 查看當前所在分支 | `git branch --show-current` | 僅顯示名稱 |
| 不使用分頁器 | `git --no-pager branch -a` | 輸出不經過 `less`，適合腳本使用 |

## 建立分支

| 功能 | 指令 | 備註 |
|------|------|------|
| 建立新分支（不切換） | `git branch new-branch` | 僅建立新分支 |
| 建立並切換（舊寫法） | `git checkout -b new-branch` | 舊指令，但仍常用 |
| 建立並切換（新寫法） | `git switch -c new-branch` | 語意更清楚，推薦用法 |

## 切換分支

| 功能 | 指令 | 備註 |
|------|------|------|
| 切換分支（舊寫法） | `git checkout branch-name` | 舊指令，支援性廣 |
| 切換分支（新寫法） | `git switch branch-name` | 推薦用法，更明確也更安全 |

## 刪除分支

| 功能 | 指令 | 備註 |
|------|------|------|
| 刪除已合併分支 | `git branch -d branch-name` | 若尚未合併會拒絕刪除 |
| 強制刪除分支 | `git branch -D branch-name` | 未合併也會刪除，請小心使用 |

## 重新命名分支

| 功能 | 指令 | 備註 |
|------|------|------|
| 改當前分支名稱 | `git branch -m new-name` | 適合用於修正拼錯的分支名 |
| 指定舊名改新名 | `git branch -m old-name new-name` | 改變其他非當前分支名稱時使用
