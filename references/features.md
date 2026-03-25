# 機能一覧

## 概要

HyperAgentsは、Meta AIが開発した自己参照型自己改善エージェントフレームワークである。エージェントが自身のコードを修正して任意の計算可能なタスクに対するパフォーマンスを最適化する。

## コア機能

### 1. 自己改善ループ (進化的最適化)

- **メインエントリ**: `generate_loop.py`
- エージェントが自身のコードベース（`task_agent.py`, `meta_agent.py`, `ensemble.py`, `select_next_parent.py` 等）を修正可能
- 世代ごとにMetaAgentがコードを改変し、評価スコアで進化を追跡
- 最大世代数の指定が可能 (`--max_generation`, デフォルト: 10)

### 2. マルチLLMサポート

- **実装**: `agent/llm.py`
- **統一インターフェース**: LiteLLM経由で複数のLLMプロバイダに対応
- **対応モデル**:

| プロバイダ | モデル | 識別子 |
|-----------|--------|--------|
| OpenAI | GPT-4o | `openai/gpt-4o` |
| OpenAI | GPT-4o-mini | `openai/gpt-4o-mini` |
| OpenAI | o3 | `openai/o3` |
| OpenAI | o3-mini | `openai/o3-mini` |
| OpenAI | o4-mini | `openai/o4-mini` |
| OpenAI | GPT-5 | `openai/gpt-5` |
| OpenAI | GPT-5-mini | `openai/gpt-5-mini` |
| OpenAI | GPT-5.2 | `openai/gpt-5.2` |
| Anthropic | Claude Sonnet 4.5 | `anthropic/claude-sonnet-4-5-20250929` |
| Anthropic | Claude 3.5 Sonnet | `anthropic/claude-3-5-sonnet-20241022` |
| Anthropic | Claude 3 Haiku | `anthropic/claude-3-haiku-20240307` |
| Google | Gemini 3 Pro | `gemini/gemini-3-pro-preview` |
| Google | Gemini 2.5 Pro | `gemini/gemini-2.5-pro` |
| Google | Gemini 2.5 Flash | `gemini/gemini-2.5-flash` |

- **リトライ機構**: exponential backoff (最大600秒)
- **最大トークン数**: 16,384

### 3. Docker隔離環境での実行

- **実装**: `utils/docker_utils.py`
- 各世代の処理を独立したDockerコンテナ内で実行
- ベースイメージ: `nvidia/cuda:13.0.0-devel-ubuntu22.04` + Python 3.12
- コンテナのライフサイクル管理: 作成 → 起動 → 実行 → リセット → 削除
- GPU対応 (CUDA)
- コンテナ間のファイルコピー機能

### 4. Git差分ベースの変更管理

- **実装**: `utils/git_utils.py`
- MetaAgentのコード変更をgit diffとして記録 (`model_patch.diff`)
- パッチファイルの系譜管理（親から子へ累積）
- コンテナ内でのパッチ適用 (`apply_diffs_container`)
- 処理後のgit resetによるクリーンな状態復元

### 5. アーカイブ管理

- **実装**: `utils/gl_utils.py`
- 全世代の記録をJSONL形式で追記保存 (`archive.jsonl`)
- 世代ごとのメタデータ管理 (`metadata.json`)
- パッチファイルの追跡（`prev_patch_files` + `curr_patch_files`）
- アーカイブからのデータ読み込み（最新のみ/全件）

### 6. 親選択アルゴリズム

- **実装**: `select_next_parent.py`, `utils/gl_utils.py`
- **選択方法**:
  - `random`: ランダム選択
  - `latest`: 最新世代を選択
  - `best`: 最高スコアの世代を選択
  - `score_prop`: スコアに比例した確率で選択
  - `score_child_prop`: スコアと子ノード数を考慮した選択
- ドメイン横断のスコア平均化
- `valid_parent`フラグによる無効な親の除外
- Dockerコンテナ内での親選択も可能 (自己改善対象)

### 7. アンサンブル投票

- **実装**: `ensemble.py`, `utils/run_ensemble.py`
- アーカイブ内の全エージェントからベストスコアのエージェントの予測を使用
- 対応ドメイン: `search_arena`, `paper_review`, `imo_grading`
- サブセット (train/val/test) ごとの評価
- 最適化オプション: `only_agent`, `only_ensemble`, `both_agent_ensemble`

### 8. 段階的評価 (Staged Evaluation)

- 少数サンプルで高速な予備評価を実施
- スコアが閾値を超えた場合のみフル評価を実行
- ドメイン別の段階評価サンプル数:

| ドメイン | 段階評価サンプル数 | フル評価との割合 |
|---------|-------------------|----------------|
| search_arena | 10 | 10/100 |
| paper_review | 10 | 10/100 |
| balrog_babyai | 1 | 1/10 |
| balrog_minihack | 1 | 1/5 |
| genesis_* | 3 | 3/6 |
| polyglot | 10 | 10/60 |
| imo_grading | 10 | 10/100 |
| imo_proof | 10 | 10/60 |

## エージェント機能

### MetaAgent (自己改善エージェント)

- **実装**: `meta_agent.py`, `run_meta_agent.py`
- リポジトリ全体のコードを修正する能力
- ツール使用によるインタラクティブなコード編集
- 過去の評価結果を参照して改善方針を決定
- 残りイテレーション数の認識 (`iterations_left`)
- 出力: `model_patch.diff` (コード変更差分)

### TaskAgent (タスク解決エージェント)

- **実装**: `task_agent.py`
- ドメイン固有のタスクをJSON形式で解決
- 入力: タスク辞書 (ドメイン、質問ID、ドメイン固有フィールド)
- 出力: 予測値 (文字列) とメッセージ履歴

### ツールシステム

- **実装**: `agent/tools/`
- **bashツール** (`agent/tools/bash.py`):
  - シェルコマンドの実行
  - 120秒タイムアウト
  - 非同期実行対応
- **editツール** (`agent/tools/edit.py`):
  - ファイル作成 (create)
  - ファイル表示 (view)
  - ファイル編集 (str_replace)
  - 編集取消 (undo_edit)

### エージェントループ

- **実装**: `agent/llm_withtools.py`
- `<json>` タグベースのツール呼び出しフォーマット
- 1レスポンスにつき1ツール（`multiple_tool_calls=False` がデフォルト）
- 最大ツール呼び出し回数: 40回 (設定可能)
- 出力コンテキスト超過時の自動リトライ
- スレッドセーフなロギング (`utils/thread_logger.py`)

## 対応ドメイン

### 1. Search Arena (検索アリーナ)

- **パス**: `domains/search_arena/`
- **タスク**: 検索結果の品質評価 (人間の嗜好予測)
- **スコアキー**: `overall_accuracy`
- **データ分割**: train, val, test
- **アンサンブル**: 対応

### 2. Paper Review (論文レビュー)

- **パス**: `domains/paper_review/`
- **タスク**: 学術論文のレビュー品質評価
- **スコアキー**: `overall_accuracy`
- **データ分割**: train, val, test
- **アンサンブル**: 対応
- **データセット**: `dataset.csv` (50MB+)

### 3. Balrog (ゲームプレイ)

- **パス**: `domains/balrog/`
- **タスク**: 複数のゲーム環境でのエージェント操作
- **スコアキー**: `average_progress` (0-100を0-1に正規化)
- **データ分割**: trainのみ
- **アンサンブル**: 非対応
- **サブドメイン**:

| サブドメイン | 環境 | 説明 |
|------------|------|------|
| `balrog_babyai` | BabyAI | グリッドワールドのナビゲーション |
| `balrog_babaisai` | Baba-is-AI | ルールベースのパズルゲーム |
| `balrog_minihack` | MiniHack | Roguelikeゲーム |
| `balrog_nle` | NLE (NetHack) | NetHack Learning Environment |

- **設定**: Hydra + `config/config.yaml` (16並列ワーカー)
- **関連ファイル**: `evaluator.py`, `eval.py`, `dataset.py`, `environments/`

### 4. Genesis (ロボット制御)

- **パス**: `domains/genesis/`
- **タスク**: 物理シミュレーションでのロボット制御学習
- **スコアキー**: `average_fitness`
- **データ分割**: trainのみ
- **アンサンブル**: 非対応
- **サブドメイン**:

| サブドメイン | 環境 | 説明 |
|------------|------|------|
| `genesis_go2walking` | Go2Walking | 四足歩行ロボットの歩行 |
| `genesis_go2walkback` | Go2WalkBack | 後退歩行 |
| `genesis_go2hop` | Go2Hopping | ジャンプ |

- **設定**: Hydra + `config/config.yaml` (4096環境、1ワーカー)
- **報酬関数**: `reward/default_function.py`

### 5. IMO Grading (数学採点)

- **パス**: `domains/imo/`
- **タスク**: IMO (国際数学オリンピック) の証明を採点
- **スコアキー**: `overall_accuracy`
- **データ分割**: train, val, test
- **アンサンブル**: 対応
- **採点スケール**: incorrect(0), partial(1), almost(6), correct(7)

### 6. IMO Proof (数学証明)

- **パス**: `domains/imo/`
- **タスク**: IMOの問題に対する証明を生成
- **スコアキー**: `points_percentage`
- **データ分割**: trainのみ
- **アンサンブル**: 非対応
- **スコア計算**: `total_points / (7 * num_problems)`

### 7. Polyglot (コード生成)

- **パス**: `domains/polyglot/`
- **タスク**: SWE-benchベースのコードバグ修正
- **スコアキー**: `accuracy_score`
- **データ分割**: trainのみ
- **アンサンブル**: 非対応
- **対応言語**: Python, Rust, Go, JavaScript, C++, Java
- **特徴**: タスクごとにDockerコンテナを作成して評価
- **段階評価**: small.json (13タスク) → medium.json
- **閾値**: スコア >= 0.4 で追加評価

## ユーティリティ機能

### Docker管理 (`utils/docker_utils.py`)

- コンテナのビルド・起動・停止・削除
- コンテナ内外のファイルコピー
- コンテナ出力のロギング
- スレッドセーフなログ出力 (`safe_log`)

### Git操作 (`utils/git_utils.py`)

- git diff取得
- git patch適用
- git reset / clean
- コミットハッシュ取得

### 共通ユーティリティ (`utils/common.py`)

- JSONファイルの読み込み
- JSON抽出 (LLM応答から `<json>` タグ内を抽出)
- ファイル存在・非空チェック
- ファイル読み込み

### ドメインユーティリティ (`utils/domain_utils.py`)

- ドメイン別スコアキー取得
- ドメイン別データ分割設定
- アンサンブル対応判定
- 段階評価サンプル数・割合設定
- 評価サブセット・テストサブセット取得

### スレッドセーフロギング (`utils/thread_logger.py`)

- `ThreadLoggerManager`: スレッドローカルなロガー管理
- 並列評価時のログ衝突防止

## 分析・可視化機能

- **パス**: `analysis/`
- `plot_progress.py`: 世代ごとのスコア推移プロット（単一ドメイン / 全ドメイン統合）
- `visualize_archive.py`: アーカイブの世代ツリー可視化
- `plot_testevals.py`: テスト評価結果の分析

## ベースライン実装

- **パス**: `baselines/`
- **利用可能なベースライン**:
  - `no_selfimprove`: 自己改善なし（固定エージェント）
  - `no_archive`: アーカイブなし（最新世代のみ）
  - `dgm`: Domain-Guided Models
  - `dgm_custom`: カスタマイズ版DGM
  - 上記の組み合わせ (`dgm+no_selfimprove`, `dgm_custom+no_selfimprove`)

## コマンドラインインターフェース

### メインコマンド

```bash
python generate_loop.py \
  --domains search_arena paper_review \
  --max_generation 10 \
  --eval_samples -1 \
  --eval_workers 10 \
  --parent_selection score_child_prop \
  --optimize_option only_agent
```

### 主要オプション

| オプション | 説明 | デフォルト |
|-----------|------|----------|
| `--domains` | 評価ドメイン (複数指定可) | 必須 |
| `--max_generation` | 最大世代数 | 10 |
| `--eval_samples` | ドメインごとの評価サンプル数 (-1で全件) | -1 |
| `--eval_workers` | 並列評価ワーカー数 | 10 |
| `--parent_selection` | 親選択アルゴリズム | score_child_prop |
| `--optimize_option` | 最適化対象 | only_agent |
| `--resume_from` | 既存実行からの再開パス | なし |
| `--meta_patch_files` | 適用するメタパッチファイル | なし |
| `--run_baseline` | ベースライン実行モード | なし |
| `--eval_test` | テストセットでの評価を実行 | False |
| `--skip_staged_eval` | 段階的評価をスキップ | False |
| `--edit_select_parent` | 親選択の自己改善を許可 | False |
