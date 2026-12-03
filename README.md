# ZIGNOS MENU

ZIGNOS の公式オーバーレイ。ZIGNOS 本体のレシピツリーには入れない追加パッケージを、
コミュニティと Studio NØSa. が一緒に育てる場所です。

Gentoo の overlay に相当し、`zpkg` の `overlay` コマンドで追加します。

## 使い方

```sh
sudo zpkg overlay add zignos-menu
zpkg search <name>
sudo zpkg install <name>
sudo zpkg overlay sync          # 最新の一覧に更新
sudo zpkg overlay remove zignos-menu
```

公式 URL は組み込みなので `zpkg overlay add zignos-menu` だけで登録できます。
現在このオーバーレイは未署名のため、`ALLOW_UNSIGNED=1` が自動で記録されます。

オーバーレイは公式ツリーより先に検索されます。同じパッケージがある場合は
ZIGNOS MENU 側が優先されます。

## 構成

```
overlay.conf      # 名前・カテゴリ・対象チャンネル
apps/             # デスクトップアプリ
games/            # ゲーム
tools/            # CLI・開発ツール
```

レシピは通常のレシピディレクトリ(`version` / `build` / `depends` ...)です。
書き方は ZIGNOS 公式ドキュメントの「レシピ」を参照してください。

## パッケージを追加する

1. カテゴリの下に `<name>/` を作り、レシピを置く
2. `zpkg build <name>` でビルドを確認する
3. Pull Request を送る

ZIGNOS の stable / testing / unstable のどれでも動くレシピを歓迎します。
特定チャンネルだけで提供する場合は `overlay.conf` の `CHANNELS=` で制限できます
(例: `CHANNELS=testing unstable`)。空欄なら全チャンネルです。

## English

ZIGNOS MENU is the official ZIGNOS overlay for packages that are not part of the
base recipe tree. Add it with:

```sh
sudo zpkg overlay add zignos-menu
```

Recipes live under `apps/`, `games/` and `tools/`, in the same format as the
official tree. The overlay is searched before the official tree and currently
ships unsigned (`ALLOW_UNSIGNED=1`). Send new packages as pull requests.

## リンク

- ZIGNOS: <https://studio-nosa-tech.github.io/>
- Discord: <https://discord.gg/YSVZM5jH75>
- フォーラム: <https://github.com/studio-nosa-tech/zignos/discussions>
- ドキュメント: <https://studio-nosa-tech.github.io/docs/system/overlays/>
- レシピツリー: <https://github.com/studio-nosa-tech/zignos-recipes>
