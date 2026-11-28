# 跨站 IDS 镜像覆盖与可见性边界

镜像和 IDS 演练使用链路、授权范围、镜像回执及采集观测。数据只包含合成元信息，无真实数据包。

使用 Node.js 22.23.4。运行 `npm test` 检查资料，运行 `npm run data` 查看数据源及记录数。
`npm run data -- links` 只输出这个来源的记录。

## 输入资料

每个来源使用 UTF-8 NDJSON，每行一个对象。id 为源内的记录或业务标识，是否可重复由来源定义决定。多来源记录按各自时间字段解释。

- `data/links.ndjson`。可用字段为 `id owner vlan from to class cost`。from、to 是链路的逻辑端点，class 是监测归属，cost 为此类镜像的容量单位。
- `data/sensors.ndjson`。可用字段为 `id capacity modes reaches`。capacity 是可接收容量单位。modes 是采集层级，reaches 为接入端点。
- `data/scopes.ndjson`。可用字段为 `id owner since until sensors modes directions`。同一所有者批复的时间区间左闭右开，modes 和 directions 描述可批复镜像内容与方向。
- `data/mirror.ndjson`。可用字段为 `id link direction sensor mode epoch`。epoch 标识一个已申请或已应用的演练配置。
- `data/receipts.ndjson`。可用字段为 `id at kind mirror captureClass epoch`。kind 为 applied、seen、withdrawn 或 fetch。fetch 是传感器接收记录的演练请求。

`src/data.mjs` 提供按来源读取原始对象的入口，`data/format.json` 保存导出字段和引用的对应关系。
