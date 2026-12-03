# 構成候補

```mermaid
flowchart LR
  Browser[本体ブラウザ] --> Agent[OpenCode候補]
  Agent --> Inference[Ollama候補]
  Inference --> Model[32B級モデル]
  Agent --> Workspace[隔離された作業領域とローカル履歴]
```

Ollama + OpenCodeを第一候補とし、ローカル推論と構造化ツール呼び出しを確認する。推論エンジンの代替候補は llama.cpp、vLLM、SGLang。バージョン、ホスト実行とコンテナの選択、ネットワーク・ファイルの隔離、履歴の保存範囲は実機検証を通じて決める。

評価基準は、完全オフライン、ARM64とGB10の互換性、メモリと速度、日本語でのコーディング、ツール呼び出し、ブラウザ操作、権限制御、履歴保存とする。

- [NVIDIAのDGX Spark向けコーディングエージェント手順](https://build.nvidia.com/spark/cli-coding-agent)
- [OpenCode公式資料](https://opencode.ai/docs/)
- [Ollama公式資料](https://docs.ollama.com/)
