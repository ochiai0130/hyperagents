# データ構造

## 概要

HyperAgentsで使用されるデータ構造を、エージェントシステム、世代管理、評価、ドメイン固有、ファイルシステムの各カテゴリに分けて記述する。

## エージェントシステムのデータ構造

### AgentSystem 基底クラス (`agent/base_agent.py`)

```python
class AgentSystem(ABC):
    model: str              # 使用するLLMモデル識別子 (デフォルト: "openai/gpt-4o")
    logger_manager: ThreadLoggerManager  # スレッドセーフなロガー管理
    log: Callable           # ロギング関数

    @abstractmethod
    def forward(self, *args, **kwargs):
        pass
```

### MetaAgent (`meta_agent.py`)

```python
class MetaAgent(AgentSystem):
    def forward(self, repo_path: str, eval_path: str, iterations_left: int = None):
        # repo_path: リポジトリのパス
        # eval_path: 過去の評価結果のパス
        # iterations_left: 残りイテレーション数
        # 戻り値: メッセージ履歴 (list[dict])
```

### TaskAgent (`task_agent.py`)

```python
class TaskAgent(AgentSystem):
    def forward(self, inputs: dict) -> tuple[str, list]:
        # inputs: タスク入力辞書
        # 戻り値: (prediction: str, msg_history: list[dict])
```

### LLMメッセージ形式

メッセージ履歴の各エントリ:

```python
# LiteLLM API形式 (内部)
{
    "role": "user" | "assistant",
    "content": str  # メッセージ本文
}

# MetaGen API形式 (外部インターフェース)
{
    "role": "user" | "assistant",
    "text": str  # メッセージ本文
}
```

### LLM応答形式

```python
# get_response_from_llm() の戻り値
(
    response_text: str,        # LLMの応答テキスト
    new_msg_history: list,     # 更新されたメッセージ履歴
    info: dict                 # 追加情報 (現在は空辞書)
)
```

### ツール定義形式 (`agent/tools/`)

```python
# ツール情報 (各ツールモジュールが公開)
{
    "info": {
        "name": str,           # ツール名 ("bash", "edit")
        "description": str,    # ツールの説明
        "parameters": dict     # パラメータ定義
    },
    "function": Callable       # ツール実行関数
}
```

### ツール呼び出し形式

LLMのレスポンスに含まれるツール呼び出し:

```json
<json>
{
    "tool_name": "bash" | "edit",
    "tool_input": {
        // ツール固有のパラメータ
    }
}
</json>
```

ツール実行結果のフィードバック:

```json
<json>
{
    "tool_name": "bash",
    "tool_input": {"command": "ls -la"},
    "tool_output": "total 48\ndrwxr-xr-x ..."
}
</json>
```

### bashツール パラメータ

```python
{
    "command": str  # 実行するシェルコマンド
}
# タイムアウト: 120秒
```

### editツール パラメータ

```python
# create コマンド
{
    "command": "create",
    "path": str,       # ファイルパス
    "file_text": str   # ファイル内容
}

# view コマンド
{
    "command": "view",
    "path": str,              # ファイルパス
    "view_range": list[int]   # [開始行, 終了行] (省略可)
}

# str_replace コマンド
{
    "command": "str_replace",
    "path": str,          # ファイルパス
    "old_str": str,       # 置換対象文字列
    "new_str": str        # 置換後文字列
}

# undo_edit コマンド
{
    "command": "undo_edit",
    "path": str  # ファイルパス
}
```

## 世代管理のデータ構造

### metadata.json (各世代のメタデータ)

**パス**: `outputs/generate_{run_id}/gen_{genid}/metadata.json`

```python
{
    "gen_output_dir": str,          # 世代の出力ディレクトリパス
    "current_genid": int | str,     # 現在の世代ID (数値 or "initial")
    "parent_genid": int | str | None,  # 親世代ID
    "run_baseline": str | None,     # ベースライン設定
    "prev_patch_files": list[str],  # 親から継承したパッチファイルパス
    "curr_patch_files": list[str],  # この世代で生成されたパッチファイルパス
    "parent_agent_success": bool,   # MetaAgentの実行成功フラグ
    "optimize_option": str,         # "only_agent" | "only_ensemble" | "both_agent_ensemble"
    "agent_archive_path": str | None, # エージェントアーカイブのパス
    "can_select_next_parent": bool, # この世代が親選択の起点になれるか
    "run_eval": bool,               # 評価が実行されたか
    "run_full_eval": bool,          # フル評価が実行されたか
    "valid_parent": bool            # 有効な親として使用可能か
}
```

### archive.jsonl (アーカイブ)

**パス**: `outputs/generate_{run_id}/archive.jsonl`

追記型のJSONL形式。各行が1世代追加時の状態を記録:

```python
# 各行のスキーマ
{
    "current_genid": int | str,   # 追加された世代ID
    "archive": list[int | str]    # その時点のアーカイブ内全世代IDリスト
}
```

例:
```jsonl
{"current_genid": "initial", "archive": ["initial"]}
{"current_genid": 1, "archive": ["initial", 1]}
{"current_genid": 2, "archive": ["initial", 1, 2]}
```

### パッチファイル (.diff)

**パス**: `outputs/generate_{run_id}/gen_{genid}/agent_output/model_patch.diff`

git diff形式のテキストファイル。MetaAgentによるコード変更を記録:

```diff
diff --git a/task_agent.py b/task_agent.py
index abc1234..def5678 100644
--- a/task_agent.py
+++ b/task_agent.py
@@ -1,5 +1,7 @@
 # 変更内容
```

## 評価関連のデータ構造

### タスク入力 (inputs辞書)

TaskAgentに渡される入力:

```python
{
    "domain": str,           # ドメイン名
    "question_id": str,      # 質問・タスクID (ドメイン固有のキー名)
    # --- ドメイン固有フィールド ---
    # search_arena: 検索クエリ、検索結果など
    # paper_review: 論文内容、レビュー候補など
    # imo_grading: 証明テキスト、問題文など
    # imo_proof: 問題文など
}
```

### predictions.csv (予測出力)

**パス**: `gen_{genid}/{domain}_eval/predictions.csv`

```csv
question_id,prediction,...(入力フィールド)
q001,correct,...
q002,incorrect,...
```

- `question_id`: ドメイン固有の質問IDカラム
- `prediction`: TaskAgentの予測値 (文字列)
- その他: 入力データのフィールドがそのまま保持される

### report.json (評価レポート)

**パス**: `gen_{genid}/{domain}_eval/report.json`

#### 汎用ドメイン (search_arena, paper_review, imo_grading)

```python
{
    "overall_accuracy": float,          # 全体正解率 (0.0 ~ 1.0)
    "total_correct": int,               # 正解数
    "total": int,                       # 総問題数
    "accuracy_by_ground_truth": {       # 正解ラベル別の精度
        "<label>": {
            "precision": float,
            "recall": float,
            "correct": int,
            "total": int
        }
    },
    "label_distribution": {
        "ground_truth": {               # 正解ラベルの分布
            "<label>": float            # 割合
        },
        "prediction": {                 # 予測ラベルの分布
            "<label>": float
        }
    },
    "random_guess_accuracy": float,     # ランダム推測時の期待正解率
    "question_ids_failed": list[str],   # 不正解の質問IDリスト
    "question_ids_passed": list[str]    # 正解の質問IDリスト
}
```

#### IMO Grading 追加フィールド

```python
{
    # ...上記に加えて:
    "normalized_mean_absolute_error": float  # 正規化MAE
}
```

### ドメイン別スコアキー

| ドメイン | スコアキー | 値の範囲 | 説明 |
|---------|----------|---------|------|
| `search_arena` | `overall_accuracy` | 0.0 ~ 1.0 | 全体正解率 |
| `paper_review` | `overall_accuracy` | 0.0 ~ 1.0 | 全体正解率 |
| `imo_grading` | `overall_accuracy` | 0.0 ~ 1.0 | 全体正解率 |
| `balrog_*` | `average_progress` | 0 ~ 100 (0~1に正規化) | 平均進捗 |
| `genesis_*` | `average_fitness` | 環境依存 | 平均フィットネス |
| `polyglot` | `accuracy_score` | 0.0 ~ 1.0 | テスト通過率 |
| `imo_proof` | `points_percentage` | 0.0 ~ 1.0 | 獲得ポイント割合 |

### スコア調整 (段階評価)

```python
# フル評価未実施の場合のスコア調整
adjusted_score = raw_score * stagedeval_frac

# stagedeval_frac はドメインごとに固定:
# search_arena, paper_review: 10/100
# balrog_babyai: 1/10
# balrog_minihack: 1/5
# genesis_*: 3/6
# polyglot: 10/60
# imo_grading: 10/100
# imo_proof: 10/60
```

### アンサンブルレポート

**パス**: `gen_{genid}/report_ensemble_{domain}_{split}.json`

アンサンブル評価の結果。構造は通常の `report.json` と同一。

## ドメイン固有のデータ構造

### Balrog ドメイン

#### 環境設定 (`domains/balrog/config/config.yaml`)

```yaml
eval:
  output_dir: ./outputs
  num_workers: 16
  num_episodes:
    babyai: 10
    minihack: 5
    nle: 1
    textworld: 1
envs:
  names: [babyai, minihack, nle, textworld]
```

#### エピソードデータ

各エピソードの実行結果:
```python
{
    "episode_id": int,
    "environment": str,
    "task": str,
    "reward": float,
    "progress": float,       # 0 ~ 100
    "steps": int,
    "trajectory": list       # 行動履歴
}
```

#### InContextDataset (`domains/balrog/dataset.py`)

```python
class InContextDataset:
    # エピソードのin-context learning用データセット
    # 環境・タスクごとのデモンストレーションエピソードを管理
```

### Genesis ドメイン

#### 環境設定 (`domains/genesis/config/config.yaml`)

```yaml
eval:
  output_dir: ./outputs
  num_workers: 1
  num_episodes:
    go2walking: 6
    go2walkback: 6
    go2hop: 6
trainer:
  num_envs: 4096
envs:
  names: [go2walking]
```

#### 報酬関数 (`domains/genesis/reward/default_function.py`)

```python
# ロボット制御の報酬関数定義
# Go2Walking: 前方移動速度ベースの報酬
# Go2Hopping: ジャンプ高度ベースの報酬
```

### Polyglot ドメイン

#### TestSpec データクラス (`domains/polyglot/test_spec.py`)

```python
@dataclass
class TestSpec:
    instance_id: str
    repo: str
    version: str
    base_commit: str
    patch: str
    test_patch: str
    hints_text: str
    setup_env_script: str       # 環境セットアップスクリプト
    eval_script: str            # 評価スクリプト
    install_repo_script: str    # リポジトリインストールスクリプト
    arch: list[str]             # 対応アーキテクチャ ["x86_64", "arm64"]

    @property
    def base_image_key(self) -> str: ...
    @property
    def env_image_key(self) -> str: ...
    @property
    def instance_image_key(self) -> str: ...
```

#### Docker イメージ階層

```
base_image (言語ランタイム)
  └── env_image (依存関係インストール済み)
       └── instance_image (テストコード配置済み)
```

#### タスクリスト (JSON)

```python
# domains/polyglot/subsets/small.json
[
    "instance_id_1",
    "instance_id_2",
    ...  # 13タスク
]

# domains/polyglot/subsets/medium.json
[
    ...  # 追加タスク
]
```

#### Polyglot レポート

```python
{
    "accuracy_score": float,           # テスト通過率
    "total_resolved_ids": list[str],   # 解決済みタスクID
    "total_unresolved_ids": list[str], # 未解決タスクID
    "total_emptypatch_ids": list[str], # 空パッチのタスクID
    "total_error_ids": list[str]       # エラー発生タスクID
}
```

### IMO ドメイン

#### 採点マッピング

```python
# IMO Grading の採点スケール
grading_map = {
    "incorrect": 0,   # 不正解
    "partial": 1,     # 部分正解
    "almost": 6,      # ほぼ正解
    "correct": 7      # 完全正解
}
```

#### IMO Proof レポート

```python
{
    "points_percentage": float,  # total_points / (7 * num_problems)
    "total_points": int,
    "num_problems": int
}
```

## ファイルシステム構造

### リポジトリ構造

```
hyperagents/
├── agent/
│   ├── base_agent.py           # AgentSystem基底クラス
│   ├── llm.py                  # LLM通信
│   ├── llm_withtools.py        # ツール使用エージェント
│   └── tools/
│       ├── __init__.py         # ツールローダー
│       ├── bash.py             # bashツール
│       └── edit.py             # editツール
├── domains/
│   ├── harness.py              # 汎用評価ハーネス
│   ├── report.py               # 汎用レポート生成
│   ├── search_arena/           # 検索アリーナドメイン
│   ├── paper_review/           # 論文レビュードメイン
│   ├── balrog/                 # ゲームプレイドメイン
│   ├── genesis/                # ロボット制御ドメイン
│   ├── imo/                    # 数学ドメイン
│   └── polyglot/               # コード生成ドメイン
├── utils/
│   ├── common.py               # 共通ユーティリティ
│   ├── constants.py            # 定数定義
│   ├── gl_utils.py             # 世代ループユーティリティ
│   ├── domain_utils.py         # ドメインユーティリティ
│   ├── git_utils.py            # Git操作
│   ├── docker_utils.py         # Docker管理
│   ├── thread_logger.py        # ロギング
│   ├── run_ensemble.py         # アンサンブル実行スクリプト
│   └── run_select_next_parent.py # 親選択実行スクリプト
├── analysis/                   # 分析・可視化
├── baselines/                  # ベースライン実装
├── generate_loop.py            # メインエントリポイント
├── meta_agent.py               # MetaAgentクラス
├── task_agent.py               # TaskAgentクラス
├── run_meta_agent.py           # MetaAgent実行スクリプト
├── run_task_agent.py           # TaskAgent実行スクリプト
├── ensemble.py                 # アンサンブル投票
└── select_next_parent.py       # 親選択アルゴリズム
```

### 出力ディレクトリ構造

```
outputs/
├── initial_{domain}_{subset}_0/    # ベースライン評価結果
│   ├── predictions.csv
│   ├── report.json
│   └── agent_evals/                # 個別チャット履歴
│
└── generate_{run_id}/              # 世代ループの出力
    ├── archive.jsonl               # アーカイブ (追記型)
    ├── generate_loop.log           # 実行ログ
    │
    ├── gen_initial/                # 初期世代
    │   ├── {domain}_eval/          # train評価
    │   │   ├── predictions.csv
    │   │   └── report.json
    │   ├── {domain}_eval_val/      # val評価 (対応ドメインのみ)
    │   ├── {domain}_eval_test/     # test評価 (対応ドメインのみ)
    │   ├── metadata.json
    │   └── hyperagents/            # リポジトリコピー
    │
    ├── gen_1/                      # 第1世代
    │   ├── agent_output/
    │   │   ├── model_patch.diff    # MetaAgentの変更差分
    │   │   └── meta_agent_chat_history.md
    │   ├── {domain}_eval/
    │   │   ├── predictions.csv
    │   │   ├── report.json
    │   │   └── agent_evals/
    │   ├── report_ensemble_{domain}_{split}.json  # アンサンブル結果
    │   ├── metadata.json
    │   ├── generate.log
    │   └── ensemble.log
    │
    ├── gen_2/                      # 第2世代
    │   └── ... (gen_1と同構造)
    │
    └── ... (gen_N まで)
```

### コンテナ内のファイル構造

```
/hyperagents/                   # リポジトリ (パッチ適用済み)
├── task_agent.py               # (MetaAgentにより修正される可能性あり)
├── meta_agent.py
├── ...
│
/tmp/                           # コンテナ内の一時出力
├── agent_output/
│   ├── model_patch.diff
│   └── meta_agent_chat_history.md
├── {domain}_eval/
│   ├── predictions.csv
│   └── report.json
└── generate_{run_id}/          # コピーされたアーカイブ (参照用)
    └── ...
```
