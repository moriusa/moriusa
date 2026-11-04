# Hi there! 👋

WebアプリケーションやiOSアプリの個人開発に取り組んでいます。

フロントエンドからバックエンド、インフラ構築まで幅広く開発しています。

## 🛠 Tech Stack

| Category | Technologies |
|---|---|
| Languages | TypeScript, JavaScript, HTML, CSS, Rust |
| Frontend | React, Next.js, Tailwind CSS |
| Backend | Hono, Node.js, AWS Lambda |
| Database / ORM | PostgreSQL, Supabase, Drizzle ORM |
| Authentication | Amazon Cognito, AWS Amplify |
| Infrastructure | AWS, Terraform, AWS CDK, Docker, Vercel |
| State Management | TanStack Query, Redux Toolkit, SWR |
| Tools | Git, GitHub, pnpm, ESLint, Jest |

## 🚀 Projects

### 🌐 Web Applications

### 📚 [つみほん](https://tsumihon.com/)
**現在開発に注力しているプロジェクト**

読んだ本や読みたい本を記録・管理できるWebアプリケーションです。

**🔗 Links**
- [Web App](https://tsumihon.com/)
- [GitHub](https://github.com/moriusa/book-record)

#### Tech Stack

| Category | Technologies |
|---|---|
| Monorepo | pnpm Workspace |
| Frontend | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| State / Data Fetching | TanStack Query |
| Forms | React Hook Form |
| Authentication | Amazon Cognito, AWS Amplify, Google OAuth |
| Backend | Hono, AWS Lambda, Node.js 22 |
| API | Amazon API Gateway HTTP API |
| Database / ORM | Supabase PostgreSQL, Drizzle ORM |
| Infrastructure | AWS, Terraform |
| Deployment | Vercel |
| External API | 楽天ブックス API |
| Analytics / SEO | Google Analytics 4, Next.js Metadata API |
| Tools | pnpm, esbuild, ESLint, TypeScript |

#### 主な実装・技術的な取り組み

- **フルスタック開発**：Next.jsとHonoを用いたフロントエンド・バックエンドの開発
- **認証・認可**：Amazon CognitoによるGoogle OAuth認証とJWTを用いたAPI認可
- **データベース設計**：PostgreSQLとDrizzle ORMによるデータ管理・マイグレーション
- **インフラ構築**：TerraformによるAWSリソースのコード管理（IaC）
- **外部API連携**：楽天ブックスAPIによる書籍検索機能
- **バーコード読み取り**：ZXingを利用した書籍バーコードの読み取り
- **パフォーマンス・SEO**：Next.jsのキャッシュ機構やMetadata APIを活用

---

### 🗺️ [あにめぐり（animeguri）](https://www.animeguri.app/)

アニメ作品の聖地巡礼の記録を投稿・共有できるWebアプリケーションです。

**🔗 Links**
- [Web App](https://www.animeguri.app/)
- [GitHub](https://github.com/moriusa/animeguri)

#### Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| State / Data Fetching | Redux Toolkit, SWR |
| Forms / UI | React Hook Form, Radix UI |
| Maps | MapLibre GL, react-map-gl |
| Authentication | Amazon Cognito, AWS Amplify, Google OAuth |
| Backend | AWS Lambda, Node.js 22, TypeScript |
| API | Amazon API Gateway HTTP API, JWT Authorizer |
| Database | Supabase PostgreSQL |
| Storage / CDN | Amazon S3, CloudFront |
| Image Processing | Rust, AWS Lambda, WebP |
| Infrastructure | AWS CDK, CloudFormation |
| Location Services | Amazon Location Service (HERE) |
| External API | Annict API, 楽天ブックス API |
| Testing / Tools | Jest, ESLint, TypeScript |
| Analytics | Google Analytics |

#### 主な実装・技術的な取り組み

- **地図機能**：MapLibre GLを利用した聖地巡礼スポットの表示
- **認証・認可**：Amazon Cognitoによるメール・パスワード認証、Google OAuth
- **画像アップロード**：S3 Presigned URLによる画像アップロードとCloudFrontによる配信
- **画像処理**：RustとAWS Lambdaを用いたWebP形式への画像変換
- **位置情報**：Amazon Location Serviceを利用した位置情報機能
- **インフラ構築**：AWS CDKとCloudFormationによるインフラのコード管理
- **外部API連携**：Annict APIや楽天ブックスAPIを利用したコンテンツ取得
- **画像関連機能**：Exif情報の読み取り、画像クロップ、Lightbox表示

---

### 📱 iOS Applications

#### 🎤 [うたともノート](https://apps.apple.com/us/app/うたともノート/id6799356951)
カラオケの採点記録や歌唱リストを管理できるiOSアプリです。

#### 🖼️ [Pico - 画像圧縮・変換](https://apps.apple.com/us/app/pico-画像圧縮-変換/id6803106033)
画像の圧縮や形式変換を手軽に行えるiOSアプリです。

#### 🍽️ [Mogu - ごはんの輪](https://apps.apple.com/us/app/mogu-ごはんの輪/id6805460176)
親しい友人や家族と食事の記録を共有できるクローズドSNSアプリです。
