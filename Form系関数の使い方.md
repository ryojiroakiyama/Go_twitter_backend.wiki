```
FormValue:　application/x-www-form-urlencoded, URLクエリ, multipart/form-data に対応, 一つのkeyにつき最初にマッチしたものしか取れない, valueが取れる
FormFile : multipart/form-dataのみ, 一つのkeyにつき最初にマッチしたものしか取れない, fileが取れる
```
詳しくは https://www.twihike.dev/docs/golang-web/forms