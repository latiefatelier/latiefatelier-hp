# 地域集客の運用・公開確認

更新：2026年11月16日。対象：https://latiefatelier.com/

## 今回の実装

既存SEO下書きPR #1（110d076cbdd7328efc7fdd71f1b2a92283543012）を起点に、9ページの既存URL・CNAME・canonical・サイトマップを維持。アイボリーとブラウンのデザイン、原本から作った実施術写真、悩み別解説、ネット予約・LINE相談を整備。

営業時間は月火定休、水〜金15:00〜18:00、土日10:00〜18:00。トップのHairSalon構造化データも一致。これはAtelier担当枠の情報であり、店舗全体の営業枠と混同しない。祝日・最終受付は断定せず予約先・LINEで確認する。

予約先はBest Hair Latief店舗内の石田学指名。storeId=H000819673、stylistId=T001129687を全予約リンクで維持。メニュー選択後に石田学の日時選択画面へ進めることを確認。予約・フォーム・LINEメッセージは送信していない。

料金は2026年11月16日にホットペッパーの通常メニュー表示から確認できたものだけを掲載。税込、トリートメント込み等の名称、クーポンとの条件差を説明。未確認の組み合わせ価格やカットの有無は補っていない。古いpriceRangeと価格Offerの構造化データは除去。

## 検証

verify_site.pyで9ページのH1、固有title/description、canonical、JSON-LD解析、営業時間、内部リンクとフラグメント、画像参照とsrcset、予約パラメーター、サイトマップ、CNAME、原本ハッシュ、HTTP 200を確認。

ブラウザで375・768・1440px幅の9ページ（計27表示）を確認し、横はみ出し・読み込み済み画像の破損・ヘッダーのはみ出しなし。スマホのメニュー開閉・リンク選択・固定予約導線と比較写真を確認。実機iPhone Safari、Googleのリッチリザルトテスト、Lighthouseの点数測定は未実施。

## 外部サービスと公開

Googleビジネスプロフィールは管理権限がなく、操作・新規作成・権限申請の対象外。更新をHP改修の完了条件にしない。

ホットペッパーの営業時間・予約枠・メニューは読み取りのみで編集していない。HPの変更で外部情報が更新されるものではない。

Search Consoleにはアクセスしておらず、サイトマップ送信・検索順位測定は未実施。アクセス解析は後続作業でGA4の接続設定を完了した（末尾参照）。公開指示後、権限がある場合だけ既存設定を確認して対応する。検索順位・来店数・予約増加を保証しない。

2026年11月16日、プレビュー確認後にユーザーから本番公開の指示を受領。既存PR #1を最終変更に更新し、mainから従来のGitHub Pagesへ反映する。公開後の確認結果は作業記録に残す。

## 公開前の確認

- 写真の公開許可と、施術説明が担当者の実際の方針に合うこと。
- 通常料金と適用条件。祝日・最終受付は確認できるまで現在の相談案内を維持。
- プレビューでの文章・写真・配色の最終確認と公開指示。

画像と動画の採用理由・未確認事項はIMPLEMENTATION_REVIEW.mdを参照。

## 追加SEO点検（2026年11月16日）

- 料金・ブログのtitle/descriptionとSNS用メタ情報を、所在地とページ内容に合わせて統一。
- 全9ページのWebPage/ImageGallery情報を、共通WebSite・HairSalonへ結び付けた。担当者ページには確認済みの氏名・職業・所属のみのPerson情報を追加。著者・監修・口コミ・受賞歴などは推測していない。
- 下層ページすべてに画面上のパンくずを設置し、BreadcrumbListの表示名と一致させた。
- 汎用的な「詳しく読む」を、リンク先の内容が分かる文章に変更。
- 実施術写真のaltを施術前後と内容が分かる記述に整理。所在地・メニュー名の羅列はしていない。
- 既存サイトマップに、ページで実際に表示する実写写真の画像URLを追加。AI比較画像と背景編集候補は実写画像一覧に含めていない。
- 全9ページの静的検証に加え、変更した見える要素を375px・1440pxで確認。横はみ出しなし。

検索意図の候補（検索数・競合・順位の計測結果ではない）：

| ページ | 対応する相談・検索の候補 |
| --- | --- |
| トップ | 東大阪・弥刀の髪質改善、縮毛矯正、美容室 |
| aging-hair.html | エイジング毛のうねり・広がりと縮毛矯正 |
| hair-treatment.html | 髪質改善と縮毛矯正の違い・選び方 |
| bleached-hair.html | ブリーチ毛の酸性縮毛矯正相談 |
| hairstyle.html | 酸性縮毛矯正・髪質改善の実施術写真 |
| pricing.html | 縮毛矯正・髪質改善の通常料金と条件 |

公開後、Search Consoleの権限が利用できる場合は、サイトマップ送信・URL検査・検索語句/表示回数/クリック数の確認へ進む。問い合わせや予約への遷移と、予約完了件数は分けて評価する。順位上昇や検索結果での特別表示は保証しない。

確認したGoogle公式資料：
- https://developers.google.com/search/docs/essentials?hl=ja
- https://developers.google.com/search/docs/appearance/structured-data/local-business?hl=ja
- https://developers.google.com/search/docs/appearance/structured-data/breadcrumb?hl=ja
- https://developers.google.com/search/docs/appearance/google-images?hl=ja
- https://developers.google.com/search/docs/crawling-indexing/links-crawlable?hl=ja

## アクセス集計の準備

GA4用の共通タグ、予約・LINE・SNS・地図・補助フォームのクリック計測、アクセス解析とCookieの説明ページを追加。Googleアナリティクスのアカウント作成後、測定ID G-FSP5PN85QDをサイトへ設定済み。リンク先・ボタン位置のカスタム定義と、予約クリック・LINEクリックのキーイベントを登録した。本番ホスト以外は送信しない。公開前のため収集は開始していない。詳細はANALYTICS_GUIDE.mdを参照。


## 2026年11月29日の改修

- 所有者が選んだ生成イメージをトップのヒーローに使用。実施術写真とは分離し、「イメージ」と表示。施術写真の原本・比較ペアは変更しない。
- トップのタイトルと本文で酸性縮毛矯正を主軸にし、カラー・カットへの案内を追加。
- color-cut.htmlに地域・相談内容・確認済み通常料金・予約方法・店舗案内を掲載。セット料金・所要時間・未確認の効果や事例は作成しない。
- 固有のtitle、description、canonical、OGP、WebPage / Service / BreadcrumbListのJSON-LDを設定。トップ・ナビ・フッター・料金ページから内部リンク。サイトマップに追加。
- 生成ヒーローは実施術画像のサイトマップには含めず、HairSalonの写真情報には実店舗と実施術写真を維持。
- GA4では/color-cut.htmlを独立したページとして計測。予約・LINEクリックは既存のイベントを維持する。
- Googleビジネスプロフィールは操作対象外。Search Consoleの登録・所有権確認・手動のインデックス登録リクエストは今回の実装に含めない。順位や検索結果への反映時期は保証しない。

参照: https://developers.google.com/search/docs/essentials?hl=ja
参照: https://developers.google.com/search/docs/appearance/structured-data/local-business?hl=ja
