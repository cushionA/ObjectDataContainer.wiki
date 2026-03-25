# Zabuton Container Pack - Wiki

Zabuton Container Pack のWikiへようこそ。

**[English](Home)**

## ページ一覧

- [インストール](Installation_JP)
- [Source Generator ガイド](Source-Generator-Guide_JP)
- [ランタイムコンテナ](Runtime-Containers_JP)
- [API リファレンス](API-Reference_JP)
- [パフォーマンス](Performance_JP)

## 概要

Zabuton Container Pack は2つのカテゴリのツールを提供します:

1. **Source Generator** — `[ContainerSetting]` 属性から高性能なゼロアロケーションコンテナを自動生成。SoA（Structure of Arrays）メモリレイアウトと `UnsafeList<T>` によるキャッシュフレンドリーな連続アクセスを実現。

2. **ランタイムコンテナ** — ゲーム開発でよく使うパターン向けの汎用コンテナ21種: 空間ハッシュ、優先度プール、クールダウン、時間制限データ、ステートマシン、疎密集合、重み付き抽選、ヒット重複排除、スタック可能エフェクトなど。
