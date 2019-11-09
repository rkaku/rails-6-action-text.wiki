
# new -> OpenSSL::PKey::EC

# new(obj) -> OpenSSL::PKey::EC

[PARAM] obj: ECオブジェクトの生成元(EC オブジェクト or EC::Group オブジェクト or 文字列)

引数が OpenSSL::PKey::EC オブジェクトである場合には、 そのオブジェクトのコピーを返します。

引数が曲線の名前の文字列である場合には、その曲線で定義される 群がパラメータとして設定されます。

鍵対は含まれません。

引数が DER 形式もしくは PEM 形式の文字列である場合は、その内容を 読み込んで EC オブジェクトを出力します。

その内容によって 鍵対の両方、もしくは公開鍵のみ含まれています。

# dh_compute_key(pubkey) -> String

[PARAM] pubkey: 相手の公開鍵

自分の秘密鍵と相手の公開鍵から ECDH によって鍵文字列を計算し、返します。

相手の公開鍵は OpenSSL::PKey::EC::Point オブジェクトである必要があります。

# dsa_sign_asn1(data) -> String

[PARAM] data: 署名対象のデータ(文字列)

秘密鍵を用い、data に ECDSA で署名します。

結果は文字列として返します。

# sa_verify_asn1(data, sig) -> bool

[PARAM] data: 署名対象のデータ(文字列)
[PARAM] sig: 署名データ(文字列)

公開鍵を用い、署名を ECDSA で検証します。

検証に成功した場合は true を返します。

# generate_key -> self

鍵ペアを乱数で生成します。

# private_key -> OpenSSL::BN | nil

秘密鍵となる整数を返します。

鍵が設定されていない場合は nil を返します。

# private_key=(privkey)

nil を渡すことで EC オブジェクトが公開鍵のみを持つ状態に変更できます。

# private_key? -> bool

EC オブジェクトが秘密鍵を保持していれば真を返します。

# public_key -> OpenSSL::PKey::EC::Point | nil
公開鍵となる楕円曲線上の点を表すオブジェクトを返します。

鍵が設定されていない場合は nil を返します。

# public_key? -> bool

EC オブジェクトが公開鍵を保持していれば真を返します。

OpenSSL::PKey::EC#generate_key 

# to_der -> String

鍵を DER 形式の文字列に変換します。

# to_text -> String

鍵を人間が読める形式に変換します。