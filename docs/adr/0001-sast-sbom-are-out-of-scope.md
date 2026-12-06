# ADR-0001: SAST / SBOM はテンプレートに含めない

## ステータス

承認

## コンテキスト

セキュリティ機能として SAST（Semgrep 等）と SBOM 生成（CycloneDX 等）の導入を検討した。

## 決定

どちらもテンプレートには含めない。依存脆弱性対策は OSV-Scanner と Dependabot に集約する。

## 結果

- SAST: Astro は静的サイト生成が中心で、SQL injection / SSRF など主要な SAST 対象が存在しない。XSS も Astro のデフォルトエスケープでカバーされる
- SBOM: 一般的な Web サイトでは不要。コンプライアンス要件（EU CRA、政府調達等）が発生したプロジェクト側で個別に導入する
- 必要になった場合、呼び出し元プロジェクトに追加する前提
