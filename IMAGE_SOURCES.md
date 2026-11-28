# 画像の出典・権利メモ（IMAGE_SOURCES.md）

本作で使う画像の出所と扱いを記録する。方針は既存作（各サバイバル編の MANIFEST／IMAGE_SOURCES）に倣う。

## 大翔・他キャストの時代別写真（公開済みの公式素材）

| 本作パス | 出所 | 備考 |
|---|---|---|
| `assets/hiroto/hiroto.jpg` / `hiroto-big.jpg` | `~/workspace/produce-uragawa/assets/s1/`（PRODUCE 101 JAPAN 公式プロフィール写真） | 世に出ている年の公式写真として扱う（発掘・スキャンダルで解放されるものとして扱わない） |
| `assets/cast2019/*.jpg` | 同上（S1キャスト公式プロフィール） | 名簿表示用。ファイル名と表示名の対応は v1 時点で確実なもののみ採用 |

## 男装版なお（AI生成・本人の同一性リファレンスから生成）

- 同一性の基準: 本人提示の男版ビジュアル（2026年版）。時代別プロフィール3点が確定済みリファレンス。**現行の正式基準は face2**（鼻翼を狭く・鼻筋を細くした新フェイス、2026-11-09 本人承認。詳細は `docs/ASSETS_NAO.md` §0）。旧フェイスのファイル（`profile.jpg` 等の一部）は画面表示には使わず、名簿等の表示は face2 系に統一済み。
- 2019年版プロフィールは本人のOKで確定（日プ制服版）。初回生成の白T版は本人が「別人すぎる・顔が茶色い」と却下し**使用禁止**。
- 生成基準: 顔は基準と同一人物、肌は元の白さのまま（褐色化させない）、ほくろ等の特徴を維持。生成後は目視確認し、別人化したものは採用しない。
- 格納先: `assets/nao/<時代>/`。詳細な棚卸しは `docs/ASSETS_NAO.md`。

| 本作パス | 内容 | 生成リファレンス |
|---|---|---|
| `assets/nao/2019/profile.jpg` | 2019・日プ制服プロフィール（確定） | 2026年版ビジュアル → 時代寄せ生成（制服版） |
| `assets/nao/2019/practice.jpg` | 2019・練習室カット | 2019制服プロフィール |
| `assets/nao/2019/dorm.jpg` | 2019・宿舎日常カット | 2019制服プロフィール |
| `assets/nao/2019/stage.jpg` | 2019・ステージ衣装カット | 2019制服プロフィール |
| `assets/nao/2019/ranking-close.jpg` | 2019・順位発表近接カット | 2019制服プロフィール |
| `assets/nao/2019/cafeteria.jpg` | 2019・食堂の夜（半分このプリン） | 2019 face2プロフィール（全身） |
| `assets/nao/2021/ranking-close.jpg` | 2021・ファイナルの夜 近接カット | 2021年版プロフィール |
| `assets/nao/2021/shop-night.jpg` | 2021・売店の夜（プリンのカップ） | 2021年版プロフィール |
| `assets/nao/2023/ranking-close.jpg` | 2023・順位発表の夜 近接カット | 2023年版プロフィール |
| `assets/nao/2023/konbini-night.jpg` | 2023・コンビニの夜（三角キンパと窓の外） | 2023年版プロフィール |
| `assets/nao/2023/nxd-night.jpg` | NXD期・夜の練習室 | 2023年版プロフィール |
| `assets/nao/2023/stage-duo.jpg` | 2023（周B）・二人のステージ（客席からの後ろ姿、人物特定なし） | テキストのみで生成 |
| `assets/nao/2023/nxd-daily.jpg` | NXD期・夕方の路地を歩く二人（後ろ姿、人物特定なし） | テキストのみで生成 |
| `assets/nao/common/stream-song.jpg` | 現在・歌枠の手元（ギターとコンデンサーマイク、人物特定なし） | テキストのみで生成 |
| `assets/nao/2021/*.jpg` | 2021・創造営編カット（練習／日常／ステージ） | 2021年版プロフィール |
| `assets/nao/2023/*.jpg` | 2023・ボイプラ編カット（練習／日常／ステージ／チッケム） | 2023年版プロフィール |
| `assets/nao/common/audience-back.jpg` | 0周目差分演出用・客席の後ろ姿（人物特定なし） | テキストのみで生成 |

## なお本人の写真

- 本作での使用許可は未確定。許可が出るまで使わない（現在編の表示素材は空欄で設計）。
| `assets/hiroto21/hiroto.jpg` / `assets/cast2021/*.jpg` | `~/workspace/chuang-uragawa/assets/cast90/`（創造営2021 公式プロフィール写真） | 2021編の名簿表示用。世に出ている年の公式写真として扱う |
| `assets/hiroto23/hiroto.jpg` / `assets/cast2023/*.jpg` | `~/workspace/boysplanet-uragawa/assets/cast/`（BOYS PLANET 公式プロフィール写真） | 2023編の名簿表示用。世に出ている年の公式写真として扱う |
