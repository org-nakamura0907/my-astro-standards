# my-astro-standards

Astro プロジェクト向けの copier テンプレート。[my-standards](https://github.com/org-nakamura0907/my-standards) と組み合わせて使用する。

## 使い方

プロジェクトディレクトリで、以下の順にテンプレートを適用する。

```bash
# 1. ベーステンプレート（言語非依存の共通ファイル）
copier copy https://github.com/org-nakamura0907/my-standards.git .

# 2. Astro テンプレート（Astro + Biome + Vitest + Playwright）
copier copy https://github.com/org-nakamura0907/my-astro-standards.git .
```

## 構成

- パッケージマネージャ: pnpm
- lint/fmt: Biome
- ユニットテスト: Vitest
- E2E テスト: Playwright

## 更新

ベースと言語テンプレートはそれぞれ独立して更新する。

```bash
copier update --answers-file .copier-answers.standards.yml
copier update --answers-file .copier-answers.astro.yml
```
