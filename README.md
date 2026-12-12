# Yii 1.1 應用程式與部落格範例

這份 2014 年的練習包含兩個名稱相近的目錄。想了解文章和留言如何運作，可以直接從 [demos/blog](demos/blog/) 開始。想看一個基本的 Yii 應用程式，則從 [blog](blog/) 開始。

| 入口 | 主要內容 | 建議閱讀 |
| --- | --- | --- |
| [blog/index.php](blog/index.php) | 首頁、聯絡表單、登入頁 | [SiteController](blog/protected/controllers/SiteController.php)、[站台設定](blog/protected/config/main.php) |
| [demos/blog/index.php](demos/blog/index.php) | 文章與留言 | [PostController](demos/blog/protected/controllers/PostController.php)、[CommentController](demos/blog/protected/controllers/CommentController.php)、[SQLite 結構](demos/blog/protected/data/schema.sqlite.sql) |

兩個入口都載入同一份 [Yii 框架](framework/)，[YiiBase](framework/YiiBase.php) 回報的版本為 `1.1.15-dev`。`blog/` 使用框架範本內附的測試資料。請只在隔離環境研究這份舊版程式。

Yii 開發團隊的 [原始安裝與入門說明](README)、[版本紀錄](CHANGELOG) 和 [授權](LICENSE) 仍保留在根目錄。

## 留言已儲存，為什麼文章頁仍看不到？

在框架內附的部落格裡，[留言設定](demos/blog/protected/config/params.php) 啟用 `commentNeedApproval`。假設一篇文章目前有兩則已核准的留言，第三則剛通過表單驗證並儲存。

1. [Post::addComment()](demos/blog/protected/models/Post.php) 將新留言狀態設為 `STATUS_PENDING`。模型裡的 `comments` 與 `commentCount` 關聯都只選取已核准留言，重新讀取文章後仍會看到兩則。
2. 管理員核准後，[Comment::approve()](demos/blog/protected/models/Comment.php) 將狀態改為 `STATUS_APPROVED`。若儲存成功，再次載入文章時，清單和筆數才會一起增加。

可對照 [Yii 1.1 部落格教學的留言流程](https://www.yiiframework.com/doc/blog/1.1/en/comment.create)，分開檢查資料是否寫入、狀態是否已核准，以及顯示時的篩選條件。
