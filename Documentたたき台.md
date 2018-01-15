rouletteは、ハイパフォーマンスと高可用性を伴うPubSubメッセージングシステムを実現するためのライブラリです。

前提

- pubsub用のミドルウェアとしてはgnatsd(link)を想定しています。
- gnatsdのクライアントライブラリとしてgnat(link)を利用しています。
- プロトコルはnats.ioを参照してください

## Hash-Ring-ed gnatsd cluster

gnatsdはクラスタ構成を組む事が出来ます。

https://nats.io/documentation/server/gnatsd-cluster/

ここに並べられたそれぞれのサーバーは、full-meshのネットワークを組み,
クライアントからpublishメッセージを受け取った際には、one-hopで各メンバーに配信します。


