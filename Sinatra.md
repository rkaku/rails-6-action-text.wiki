```
[Anzei](http://slamdunk.get0ver.net/anzai/305)
```

[Sinatra シンプルなJSON API サーバーに手を加える（RSpecでテスト）](https://t-kojima.github.io/2018/06/26/0021-sinatra-simple-json-api-3/)

[Sinatra rspecでJSON APIをテストするにはどうすればいいですか？](https://codeday.me/jp/qa/20190403/536998.html)

[SinatraのインストールとRspecでテストする](https://48n.jp/blog/2016/04/20/try-sinatra/)

[独自のコントローラクラスを作成している sinatra を rspec でテストする](https://hawksnowlog.blogspot.com/2017/06/sinatra-tests-with-rspec.html)

[sinatraでの最小限のアプリを作る](https://qiita.com/yukihigasi/items/284418046b8aac55d05b)

[【React(TypeScript)&Sinatra】React(TypeScript)からSinatraで作成したAPIを叩く
](https://qiita.com/masa08/items/182fe689d370d2bcef53)

[CORSまとめ](https://qiita.com/tomoyukilabs/items/81698edd5812ff6acb34
)

[SinatraでJSONを受け取る方法](https://qiita.com/genya0407/items/cafd67d91d84c045dd98)




```ruby
post "/api" do
  request.body.rewind  # 既に読まれているときのため
  data = JSON.parse request.body.read
  "Hello #{data['name']}!"
end
```