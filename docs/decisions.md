# 意思決定ログ

| 決定 | 理由・検証条件 |
|---|---|
| DGX Spark本体のブラウザから利用する | 初回構成の接続経路を本体内に絞る。 |
| Ollama + OpenCode と `qwen3.6:35b-a3b-mtp-q4_K_M` を初回検証候補にする | DGX Spark向けの公式手順をもとに着手できる。採用判断は受入試験後。本格的なモデル・量子化比較はMVP完成後に行う。 |
| 通常運用は完全オフライン | ブラウザ、推論、ツール、履歴が外部通信を遮断しても使えることを確認する。 |
| GitHubでは公開リポジトリを使う | 公開審査を通過した成果物と構築ノートの要約を、意味のあるコミット単位で管理する。詳細な作業記録はローカルで管理する。 |

[NVIDIAのOpenCode手順](https://build.nvidia.com/spark/cli-coding-agent/opencode) · [Ollamaのモデル情報](https://ollama.com/library/qwen3.6:35b-a3b-mtp-q4_K_M)
