# 処理遷移

## 概要

HyperAgentsは、自己参照型の自己改善エージェントフレームワークである。エージェントが自身のコードベースを修正し、ベンチマークタスクでのパフォーマンスを進化的ループを通じて向上させる。

## システム全体の処理フロー

```
┌─────────────────────────────────────────────────────────────────┐
│                     generate_loop.py (メインエントリ)              │
│                                                                 │
│  1. 初期化                                                       │
│     ├── Dockerクライアント接続                                     │
│     ├── ドメイン設定・サブセット決定                                  │
│     └── setup_initial_gen() で初期世代(gen_initial)を作成           │
│                                                                 │
│  2. 世代ループ (genid = start_genid ~ max_generation)             │
│     ├── generate() 関数で1世代分の処理                              │
│     ├── アーカイブ更新 (archive.jsonl)                             │
│     ├── Polyglotドメイン評価 (該当時)                               │
│     ├── アンサンブル評価 (該当時)                                    │
│     ├── 分析プロット生成                                           │
│     └── 次世代の親選択                                             │
│                                                                 │
│  3. 結果出力                                                      │
│     └── outputs/generate_{run_id}/ に全結果を保存                   │
└─────────────────────────────────────────────────────────────────┘
```

## メインループの処理遷移 (`generate_loop.py`)

### Phase 1: 初期化

```
main() → generate_loop()
  │
  ├── docker.DockerClient() でDocker接続
  ├── setup_initial_gen() (utils/gl_utils.py)
  │   ├── リポジトリのコピーを作成 (gen_initial/{REPO_NAME}/)
  │   ├── ベースライン評価結果をコピー (outputs/initial_{domain}_{subset}_0/)
  │   └── git commit hashを取得
  │
  ├── 初期ノード作成
  │   ├── meta_patch_filesなし → "initial"ノードをアーカイブに追加
  │   └── meta_patch_filesあり → ノード0を作成し評価を実行
  │
  └── 初期アンサンブル評価 (該当する場合)
```

### Phase 2: 世代ループ (`generate()`)

各世代で以下の処理が順次実行される:

```
generate(current_genid, parent_genid)
  │
  ├── 1. ローカル出力フォルダ作成 (gen_{current_genid}/)
  │
  ├── 2. Dockerコンテナ作成・起動
  │      build_container() → container.start()
  │
  ├── 3. パッチ適用
  │      ├── メタパッチ適用 (初期ノードのみ)
  │      └── 親からの系譜パッチ適用
  │          apply_diffs_container(container, patch_files)
  │
  ├── 4. MetaAgent実行 (run_meta_agent=True の場合)
  │      ├── 過去世代の評価結果をコンテナにコピー
  │      ├── run_meta_agent.py をコンテナ内で実行 (6時間タイムアウト)
  │      │   └── MetaAgent.forward() → chat_with_agent() → ツール使用ループ
  │      ├── エージェント出力をローカルにコピー
  │      ├── model_patch.diff の存在確認
  │      └── コンパイルチェック
  │
  ├── 5. 評価
  │      ├── 段階的評価 (staged eval)
  │      │   ├── 少数サンプルで評価 (get_domain_stagedeval_samples)
  │      │   └── スコア > 0 なら次の評価へ
  │      └── フル評価
  │          ├── eval_produced_agent() でドメイン別評価
  │          │   ├── domains.harness を実行 → predictions.csv
  │          │   └── domains.report を実行 → report.json
  │          └── 結果をコンテナからローカルにコピー
  │
  ├── 6. クリーンアップ
  │      ├── git reset --hard でコンテナのリポジトリをリセット
  │      ├── cleanup_container() でコンテナ削除
  │      └── metadata.json を保存
  │
  └── 7. 後処理
       ├── アーカイブ更新 (update_and_save_archive)
       ├── Polyglot評価 (該当時: run_harness_polyglot)
       ├── アンサンブル評価 (該当時: get_ensemble_scores_container)
       ├── 分析プロット生成
       └── 次世代の親選択
```

### Phase 3: 親選択

```
select_next_parent() (select_next_parent.py)
  │
  ├── アーカイブ内の全世代を走査
  ├── 各世代のvalid_parentフラグを確認
  ├── ドメイン別スコアを取得 (val splitがあればvalを使用)
  ├── ドメイン間でスコアを平均化
  └── 候補からランダムに親を選択
```

## エージェント処理フロー

### MetaAgent の処理遷移

```
MetaAgent.forward(repo_path, eval_path)
  │
  ├── 指示文の構築: "Modify any part of the codebase at `{repo_path}`."
  │
  └── chat_with_agent() (agent/llm_withtools.py)
       │
       ├── ツール読み込み (load_tools)
       │   ├── bash ツール: コマンド実行 (120秒タイムアウト)
       │   └── edit ツール: ファイル作成/表示/編集/取消
       │
       ├── システムプロンプト構築 (ツール使用方法を含む)
       │
       └── ツール使用ループ (最大40回)
            ├── LLMにメッセージ送信 (get_response_from_llm)
            ├── レスポンスからツール呼び出しを抽出 (<json>タグ)
            ├── ツール実行 (process_tool_call)
            ├── ツール結果をメッセージ履歴に追加
            └── 次のツール呼び出しがなくなるまで繰り返し
```

### TaskAgent の処理遷移

```
TaskAgent.forward(inputs)
  │
  ├── 入力辞書からドメイン情報を取得
  ├── 指示文の構築 (JSON形式で応答するよう指示)
  │
  ├── chat_with_agent() でLLMに問い合わせ
  │
  └── 応答からJSONを抽出
       ├── extract_jsons() で "response" フィールドを取得
       └── 失敗時は "None" を返す
```

### LLM通信フロー (`agent/llm.py`)

```
get_response_from_llm(msg, model, msg_history)
  │
  ├── メッセージ履歴のフォーマット変換 (text ↔ content)
  ├── モデル別パラメータ設定
  │   ├── GPT-5系: temperature未設定、max_completion_tokens使用
  │   ├── Claude Haiku: max_tokens上限4096
  │   └── その他: temperature + max_tokens
  │
  ├── litellm.completion() でAPI呼び出し
  │   └── エラー時はexponential backoff (最大600秒)
  │
  └── レスポンスをメッセージ履歴に追加して返却
```

## ドメイン別評価フロー

### 汎用ドメイン (search_arena, paper_review, imo_grading, imo_proof)

```
domains/harness.py → harness()
  │
  ├── ドメイン固有のユーティリティモジュールをインポート
  ├── TaskAgentを動的にロード (load_task_agent)
  ├── データセット読み込み (CSV)
  │
  ├── ThreadPoolExecutor で並列評価
  │   └── run_agent() × N
  │       ├── TaskAgent インスタンス作成
  │       ├── format_input_dict() で入力整形
  │       └── agent.forward(inputs)
  │
  ├── predictions.csv に保存 (定期チェックポイント)
  │
  └── domains/report.py → report()
       ├── 正解率計算
       ├── ラベル別精度・再現率
       ├── 分布分析
       └── report.json に保存
```

### Balrog ドメイン (ゲームプレイ)

```
domains/balrog/eval.py → harness_balrog()
  │
  ├── Hydra設定読み込み (config.yaml)
  ├── EvaluatorManager 作成
  │
  └── 各環境 (BabyAI, MiniHack, NLE, TextWorld) で評価
       ├── 環境ラッパー初期化
       ├── エージェント作成
       ├── エピソード実行ループ
       │   ├── 観測取得
       │   ├── エージェントの行動決定
       │   └── 報酬・進捗記録
       └── report_balrog() で average_progress を計算
```

### Genesis ドメイン (ロボット制御)

```
domains/genesis/eval.py → harness_genesis()
  │
  ├── Hydra設定読み込み
  ├── EvaluatorManager 作成
  │
  └── 各環境 (Go2Walking, Go2WalkBack, Go2Hopping) で評価
       ├── 物理シミュレーション初期化
       ├── RL学習ループ
       │   ├── 報酬関数適用
       │   └── フィットネス測定
       └── report_genesis() で average_fitness を計算
```

### Polyglot ドメイン (コード生成)

```
run_harness_polyglot() (generate_loop.py)
  │
  ├── 段階的評価
  │   ├── small.json (13タスク) で評価
  │   └── スコア >= 0.4 なら追加評価
  │
  ├── 追加評価
  │   └── medium.json を含めて評価
  │
  └── domains/polyglot/harness.py → harness()
       ├── 各コーディングタスクごとにDockerコンテナ作成
       ├── TaskAgentがコード修正 (git patch)
       ├── テストスイート実行
       └── report() で accuracy_score を計算
```

### IMO Proof ドメイン (数学証明)

```
domains/report.py → report_imo_proof()
  │
  ├── 証明生成 (harness → TaskAgent)
  ├── 証明の採点 (proofgrader.task_agent)
  │
  └── report_proof_grading()
       ├── 採点マッピング: incorrect=0, partial=1, almost=6, correct=7
       └── points_percentage = total_points / (7 * num_problems)
```

## Docker内の処理遷移

```
1. コンテナ作成
   build_container(docker_client, root_dir, image_name, container_name)
   └── Dockerfileベースのイメージ (CUDA 13.0 + Python 3.12)

2. コンテナ起動
   container.start()

3. パッチ適用
   apply_diffs_container(container, patch_files)
   └── 各パッチファイルを順次 git apply

4. 処理実行
   container.exec_run(cmd, workdir=f"/{REPO_NAME}")
   ├── run_meta_agent.py (MetaAgent: 6時間タイムアウト)
   ├── domains.harness (評価: 5時間タイムアウト)
   ├── domains.report (レポート: 3時間タイムアウト)
   └── utils.run_ensemble / utils.run_select_next_parent

5. 結果取得
   copy_from_container(container, source_path, dest_path)
   └── コンテナ内の出力をローカルにコピー

6. リセット・クリーンアップ
   ├── git reset --hard {root_commit}
   ├── git clean -fd
   └── cleanup_container(container)
```

## アンサンブル処理フロー

```
get_ensemble_scores_container()
  │
  ├── Dockerコンテナ作成・起動
  ├── パッチ適用
  ├── 出力ディレクトリをコンテナにコピー
  │
  ├── 各サブセットで:
  │   ├── utils.run_ensemble を実行
  │   │   └── ensemble.py → ensemble()
  │   │       ├── アーカイブから最高スコアのエージェントを取得
  │   │       └── そのエージェントの予測を返す
  │   ├── スコア取得
  │   └── 予測・レポートをローカルにコピー
  │
  └── クリーンアップ
```

## ファイル間の依存関係

```
generate_loop.py
  ├── utils/gl_utils.py (アーカイブ管理、スコア取得、パッチ適用)
  ├── utils/docker_utils.py (コンテナ管理)
  ├── utils/domain_utils.py (ドメイン設定)
  ├── utils/common.py (ファイル操作、JSON処理)
  ├── analysis/ (プロット生成)
  │
  ├── [コンテナ内]
  │   ├── run_meta_agent.py → meta_agent.py → agent/llm_withtools.py
  │   ├── domains/harness.py → task_agent.py → agent/llm_withtools.py
  │   ├── domains/report.py
  │   ├── utils/run_ensemble.py → ensemble.py
  │   └── utils/run_select_next_parent.py → select_next_parent.py
  │
  └── agent/
       ├── base_agent.py (基底クラス)
       ├── llm.py (LLM通信)
       ├── llm_withtools.py (ツール使用エージェント)
       └── tools/ (bash, edit)
```
