# digest(data) -> String

[PARAM] data: ダイジェストを計算する文字列

data のダイジェストを SHA256 で計算します。

# hexdigest(data) -> String

[PARAM] data: ダイジェストを計算する文字列

data のダイジェストを SHA256 で計算し、16進文字列で返します。

# new(data=nil) -> OpenSSL::Digest::SHA256

[PARAM] data: 入力文字列

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。