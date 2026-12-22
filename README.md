# Pre-SOC 2 & Pre-ISMS Security Questionnaire Templates (EN & 日本語 · 2026)

> Open-source, audit-safe security questionnaire answer templates and 1-page Trust Page (Security Overview) kits for B2B startups under 200 people — **zero hallucinated controls, zero sales fluff**.

[![Free Browser Analyzer](https://img.shields.io/badge/Free_Excel_Analyzer-Browser_Local-0b6647)](https://sigsheet-0ss.pages.dev/tools/questionnaire-analyzer/)
[![日本語版ツール](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E%E7%89%88-%E7%84%A1%E6%96%99%E3%82%B7%E3%83%BC%E3%83%88%E8%A7%A3%E6%9E%90-18181b)](https://sigsheet-0ss.pages.dev/ja/tools/questionnaire-analyzer/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Most startups don't lose enterprise deals because they lack a SOC 2 Type II or ISMS report. They lose them because someone pasted a 250-row SIG Lite / IPA Excel sheet into a generic LLM, fabricated *"SOC 2 ready / 24/7 SOC / 5-minute RTO"*, and failed the follow-up security call.

## What's Inside

| Language | Template | Best For |
|---|---|---|
| **English (US/Global)** | [12 Honest Pre-SOC 2 Questionnaire Answers](./templates/en/12-pre-soc2-answers.md) | SIG Lite, CSA CAIQ, and custom enterprise Excel sheets |
| **English (US/Global)** | [1-Page Security Overview (Trust Page)](./templates/en/one-page-security-overview.md) | Sending *before* procurement drops a 300-row sheet |
| **日本語 (Japan B2B)** | [ISMS・Pマーク未取得 誠実な代替回答 12選](./templates/ja/12-pre-isms-answers.md) | 大手企業・情シス向けセキュリティチェックシート（IPA準拠） |
| **日本語 (Japan B2B)** | [A4一枚・セキュリティ対策概要書テンプレート](./templates/ja/a4-security-overview-ja.md) | 商談初期の先出しで200問Excelを短縮・回避する構成 |
| **日本語 (Japan B2B)** | [生成AI（ChatGPT/Claude/Bedrock）審査対応テンプレート 8選（2026）](./templates/ja/genai-2026-questionnaire-answers.md) | 学習オプトアウト・ZDR・越境移転・シャドーAI統制の情シス審査 |

## Quick Comparison: Instant Pushback vs. First-Pass Approval

| Topic | Fails Procurement Review | Passes First-Pass Review |
|---|---|---|
| **SOC 2 / ISMS** | Writing "SOC 2 ready" or "compliant" with no report | Honest **No** + target audit quarter + inherited AWS/GCP SOC 2 / ISO 27001 + active controls |
| **Pen Test** | Blank cell or calling `npm audit` a pen test | Disclose **not yet completed externally** + PR review + CI/CD SAST/Dependabot + Critical <= 7d SLA |
| **Physical Security** | Bare "N/A" | **100% public cloud / zero on-prem** + NIST SP 800-88 disposal + encrypted staff laptops |
| **AI Data Training (2026)** | Unspecified / consumer AI tools | Explicit **No foundation model training** + commercial opt-out API or browser-local processing |

## Free Browser-Local Tools (Zero Server Upload, Zero Login)

Built by **SigSheet** for lean B2B teams (<200 people) who only receive 3–12 questionnaires a year:

- **Free Excel / CSV Questionnaire Triager (EN):** https://sigsheet-0ss.pages.dev/tools/questionnaire-analyzer/
- **Free 1-Page Security Overview Builder (A4 PDF / HTML / MD):** https://sigsheet-0ss.pages.dev/tools/trust-page-generator/
- **日本語版・無料セキュリティチェックシート解析（最初の15問無料Excel出力）：** https://sigsheet-0ss.pages.dev/ja/tools/questionnaire-analyzer/
- **日本語版・A4セキュリティ対策概要書（PDF/HTML無料出力）：** https://sigsheet-0ss.pages.dev/ja/tools/trust-page-generator/

## Companion Guides
- Zenn (JP): [ISMS未取得でも大企業セキュリティチェックシート200問を突破する『誠実な代替回答』12選](https://zenn.dev/sigsheet/articles/c8885d0692dc16)
- Zenn (JP): [大企業のセキュリティチェックシート200問を回避する『A4一枚のセキュリティ対策概要書』の作り方](https://zenn.dev/sigsheet/articles/baefe4e61977c9)
- DEV.to (EN): [How We Built a 100% Browser-Local Excel Security Questionnaire Triager with SheetJS](https://dev.to/sigsheet/how-we-built-a-100-browser-local-excel-security-questionnaire-triager-with-sheetjs-zero-uploads-eh9)

## License
MIT — free to adapt for your startup's security reviews. Always have your CTO or security owner verify every factual claim before signing a customer questionnaire.
