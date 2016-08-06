## 第一階段

| Method | API Path | Description
|:-----|:------|:------|
| GET | /1/post | 讀取所有文章資訊
| GET | /1/post/:id | 讀取指定的文章 (ID)
| POST | /1/post | 建立新標題、新文章
| PUT | /1/post/:id | 修改指定的資訊
| DELETE | /1/post/:id | 刪除指定文章

## 第二階段

| Method | Version | API Path | Permission | Description | MongoDB Ops
|:-----|:------|:------|:----------|:---------------|:------------|
| GET | v1.0 | /1/post | Public | 讀取所有文章資訊 | aggregate([$project, $group])
| GET | v1.0 | /1/post/:id | Public | 讀取指定的文章 (ID) | find({ _id: id })
| POST | v1.0 | /1/post | Public/Login | 建立新標題、新文章 | save()
| PUT | v1.0 | /1/post/:id | Public/Login | 修改指定的資訊 | save()
| DELETE | v1.0 | /1/post/:id | Admin | 刪除指定文章 | findByIdAndRemove(_id)

