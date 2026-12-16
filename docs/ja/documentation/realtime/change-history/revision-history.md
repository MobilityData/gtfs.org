# GTFS realtime

### 改訂履歴

#### 2026年11月

* `feed_entities.md` で想定される動作を明確化し、サービス アラートの Cause と Effect の値に関する詳細を追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/648)を参照してください。

#### 2026年9月

* 軽微な書式の問題を修正しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/641)を参照してください。

#### 2026年8月

* サービス アラートの画像を仕様に採用し、`experimental`タグを削除しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/651)を参照してください。

#### 2026年6月 

* アラートに `communication_period` と `impact_period` という二つの新しいフィールドを追加し、active_period をより適切に定義できるようにしました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/546) を参照してください。 
* サービス アラートに、新しい SPECIAL_EVENT Cause to Cause リストを追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/577) を参照してください。

#### 2026年4月 

* `gtfs-realtime.proto` のタイプミスを修正しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/541) を参照してください。 

#### 2026年2月 
 
* `SelectedTrips` の `trip_ids` 要件とカーディナリティを修正しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/609) を参照してください。 
* 不足していたスペースを追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/587) を参照してください。

#### 2025年5月

* スケジュール関係の `ADDED` を廃止し、代わりに `NEW` を導入し、`REPLACEMENT` を追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/504) をご覧ください。
* 旅程の変更に関する説明を追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/542) をご覧ください。

#### 2024年12月

* リアルタイム データのベースとなる `GTFS Schedule` フィードの `feed_info.feed_version` に一致する新しい string フィールドを追加しました。 [ディスカッション](https://github.com/MobilityData/gtfs/pull/434) を参照してください。

#### 2024年10月

* 旅行の変更に関する明確化と小さな変更。[ディスカッション](https://github.com/MobilityData/gtfs/pull/497)を参照してください。

#### 2024年3月

* 旅程変更を採用しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/403)を参照してください。

#### 2022年11月

* 削除された便のサポートを追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/352)を参照してください。

#### 2022年07月

* cause_detail と effect_detail を追加しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/332)を参照してください。
* TripUpdate.VehicleDescriptor で wheels_accessible 値を指定できるようになりました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/340)を参照してください。

#### 2021年9月

* アラートの機能/画像。[ディスカッション](https://github.com/MobilityData/gtfs/pull/283)を参照してください。

#### 2021年8月

* GTFS-NewShapes を試験的に追加。[ディスカッション](https://github.com/MobilityData/gtfs/pull/272)を参照してください。

#### 2021年4月

* TripUpdate に destination_occupancy_status を追加します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/260)を参照してください。

#### 2021年2月

* GTFS realtime の乗車率の説明を明確化。 [ディスカッション](https://github.com/MobilityData/gtfs/pull/259)を参照してください。

#### 2020年9月

* 複数車両の混雑に対応しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/237)を参照してください。

#### 2020年4月

* 停留所の割り当てに対応しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/219)を参照してください。

#### 2020年7月

* 重複した便に対応しました。[ディスカッション](https://github.com/MobilityData/gtfs/pull/221)を参照してください。
* アラート tts_header_text、tts_description_text は試験運用ではなくなりました。 [ディスカッション](https://github.com/MobilityData/gtfs/pull/229)を参照してください。
* GTFS-RT ADDED の便を、完全に指定されていないものとしてラベル付けします。[ディスカッション](https://github.com/MobilityData/gtfs/pull/230)を参照してください。

#### 2020年4月

* SeverityLevel をfinal としてマークします。[ディスカッション](https://github.com/MobilityData/gtfs/pull/214)を参照してください。
* occupancy_percentage を追加します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/213)を参照してください。

#### 2020年3月12日

* ブロック内の次の便についてTripUpdate予測を提供することを推奨します。 [ディスカッション](https://github.com/MobilityData/gtfs/pull/206)を参照してください。

#### 2019年8月

* trip_updates はフィード内でブロック順に発生する必要がないことを文書化します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/176)を参照してください。
* StopTimeUpdate.ScheduleRelationship UNSCHEDULED 値を追加します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/173)を参照してください。

#### 2019年してもよい

*アクセシビリティの問題アラート効果を追加します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/164)を参照してください。

#### 2019年2月

* GTFS realtime サービス アラートに NO_EFFECT 効果オプションを追加します。 [ディスカッション](https://github.com/MobilityData/gtfs/pull/137)を参照してください。
* Service Alerts フィードに新しい任意フィールド SeverityLevel を追加します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/136)を参照してください。
* Service Alerts フィードにテキスト読み上げ機能用の新しい任意フィールドを追加します。[ディスカッション](https://github.com/MobilityData/gtfs/pull/135)を参照してください。

#### 2018年4月

* SCHEDULED便の stop_time_update 到着と出発の要件を削除します。[ディスカッション](https: ://github.com/MobilityData/gtfs/pull/165)を参照してください。

#### 2017年8月

* GTFS realtime フィールドのセマンティック カーディナリティを定義します。 [ディスカッション](https://github.com/MobilityData/gtfs/pull/64)を参照してください。

#### 2015年1月30日

* プロトコル バッファ拡張名前空間を、まだ名前空間がない残りのすべての GTFS realtime メッセージ (`FeedMessage`や`FeedEntity`など)に追加しました。

#### 2015年1月28日

* `TripUpdate`に試験的なフィールド`delay`を追加しました ([ディスカッション](https://groups.google.com/forum/#!topic/gtfs-realtime/NsTIRQdMNN8))。

#### 2015年1月16日

* `TripDescriptor.start_time`の説明を更新しました。

#### 2015年1月8日

* 実験的な列挙型 `OccupancyStatus` を定義しました。
* 実験的なフィールド `occupancy_status` を `VehiclePosition` に追加しました ([ディスカッション](https://groups.google.com/forum/#!topic/gtfs-realtime/_HtNTGp5LxM))。

#### 2014年してもよい22日

* `StopTimeUpdate` メッセージ内の `ScheduleRelationship` 列挙型の説明を更新しました ([ディスカッション](https://groups.google.com/forum/#!topic/gtfs-realtime/77c3WZrGBnI))。
* `TripDescriptor` メッセージ内の `ScheduleRelationship` 列挙型の値から REPLACEMENT を削除しました ([ディスカッション](https://groups.google.com/forum/#!topic/gtfs-realtime/77c3WZrGBnI))。

#### 2014年10月12日2012

* `TripUpdate`プ` フィールドを追加しました。

#### 2012年5してもよい30日

* 仕様に拡張機能に関する具体的な詳細を追加しました。

#### 2011年11月30日

* 仕様の拡張機能の記述を容易にするため、主要な GTFS realtime メッセージに Protocol Buffer 拡張名前空間を追加しました。

#### 2011年10月25日

* `alert`、`header_text`、`description_text` はどちらもプレーンテキスト値であることを明確にするためにドキュメントを更新しました。

#### 2011年8月20日

* `TimeRange` メッセージのセマンティクスを明確にするためにドキュメントを更新しました。

#### 2011年8月22日

* 初期バージョン。
