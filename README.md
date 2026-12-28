# Morikan ｜ Webエンジニア

React・TypeScriptを中心に、フロントエンド開発の実務を経験してきました。個人開発では、身近な人が日々使えるWebサービスやiOSアプリを企画し、APIやデータベースの設計、AWS環境の構築、公開後の改善まで手がけています。

## つみほん ｜ 読書記録・積読管理

[サービスを開く](https://tsumihon.com/) ・ [ログインせずに本を探す](https://tsumihon.com/books/search) ・ [ソースコード](https://github.com/moriusa/book-record)

本好きな妹のために作り始めた、非公開の本棚です。読みたい本をバーコードでまとめて登録し、読み終えた日や感想を自分だけの記録として残せます。現在、最も力を入れて開発しています。

<p>
  <a href="https://tsumihon.com/"><img src="https://raw.githubusercontent.com/moriusa/book-record/8f23854a2efd5cf6460445facbe984079c12ebad/docs/screenshots/home.jpg" width="76%" alt="つみほんのPC版ホーム。月夜の本棚に10冊の表紙が並ぶ様子"></a>
  <a href="https://tsumihon.com/books/search"><img src="https://raw.githubusercontent.com/moriusa/book-record/8f23854a2efd5cf6460445facbe984079c12ebad/docs/screenshots/search.jpg" width="21%" alt="スマートフォン版の書籍検索。タイトル、著者名、ISBN、バーコードから本を探せる"></a>
</p>

- **[本棚のデータ設計](https://github.com/moriusa/book-record/blob/main/apps/api/src/db/schema.ts)**　書誌情報と個人の読書記録を別のテーブルに分け、同じ人が同じ本を二重登録しないように一意制約を設けました。
- **[新刊のおすすめ](https://github.com/moriusa/book-record/blob/main/apps/api/src/lib/recommendRecentBooks.ts)**　国立国会図書館サーチと楽天ブックスから定期的に新刊を収集。本棚にある本を除き、好きな著者やジャンルに近い作品を最大8冊選びます。

Next.js / Hono / PostgreSQL（Neon） / Drizzle ORM / Amazon Cognito / AWS Lambda / Terraform

## Mogu ｜ ごはんの輪

[App Storeで見る](https://apps.apple.com/jp/app/id6805460176) ・ ソースコード非公開

友人や家族と食事の写真を共有し、シールで気持ちを伝えられるiOSアプリです。

**開発には生成AIを活用し、実装の大部分をAIに任せました。** App Storeでの公開後も改善を続け、バージョン2.0ではホーム画面を刷新しました。みんなの投稿を振り返る「思い出」と、自分の食事を日付から探せる「カレンダー」も追加しました。

- **二重投稿の防止**　投稿と送信IDをDynamoDBにまとめて記録し、通信が途切れたときは再送前に保存結果を照会します。自動テストでは、応答が届かない場合や同じ投稿が同時に送信された場合を扱っています。
- **写真の再読み込みの削減**　一覧用のサムネイルと拡大用の画像を使い分け、同じ写真への同時リクエストをひとつにまとめます。写真を差し替えたり投稿を削除したりすると、古い写真を端末のキャッシュから取り除きます。

Swift / SwiftUI / Node.js / AWS Lambda / DynamoDB / Amazon S3 / AWS CDK

## あにめぐり ｜ アニメの聖地巡礼マップ

[サービスを開く](https://www.animeguri.app/) ・ [ソースコード](https://github.com/moriusa/animeguri) ・ [API仕様](https://github.com/moriusa/animeguri/blob/main/apiDoc.yaml)

アニメの舞台を地図で探し、訪れた場所を写真と一緒に記録・共有できるWebアプリです。写真の配信サイズを抑えるため、S3にアップロードされた画像をLambda上でリサイズし、WebPに変換する[画像処理をRustで実装](https://github.com/moriusa/animeguri/blob/main/packages/cdk/lambda/trigger/image-processor/src/main.rs)しました。

Next.js / MapLibre GL / Rust / Amazon S3 / CloudFront / AWS CDK

## うたともノート ｜ カラオケの歌唱記録

[App Store](https://apps.apple.com/us/app/うたともノート/id6799356951) ・ [ソースコード](https://github.com/moriusa/utatomo-note)

歌った曲や採点結果を記録し、ひとりでも友だちとでも振り返れるiOSアプリです。曲名やアーティスト名の表記が揺れても同じ曲として集計できるよう、[全角・半角や記号の違い](https://github.com/moriusa/utatomo-note/blob/main/src/schemas/karaokeRecordSchema.test.ts)や[日別の平均点・最高点・最低点](https://github.com/moriusa/utatomo-note/blob/main/src/features/records/utils/dailyScoreSummary.test.ts)をテストしています。

React Native / Expo / Firebase / Zod / Vitest

## ほかの作品

- [Pico](https://apps.apple.com/us/app/pico-画像圧縮-変換/id6803106033)　画像を圧縮したり、ファイル形式を変換したりできるアプリです。
