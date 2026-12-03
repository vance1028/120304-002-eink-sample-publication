# 外贸档口电子货签的实物换陈与多语报价

使用 Node.js 24 和 npm。设备标识、工况和往来订单均为本地合成资料。

## 现场资料

`displayWire` 的 `recv` 是传输确认，`optical` 来自手持机看到的屏幕区域、显示版本和当时架位。整屏型的命令不支持对单一区域写入。 `shelfProof` 的价牌 `paper` 为店员签的临时现场凭证，只在 `until` 前对应架位。 `displayRef` 包含标签屏上价框与商品区的版本，不能用线上新版本追改。`buyer` 的 `accepted` 是已交付买家的确认。

`moves` 的 `scanAt` 为巡场手持机本地时序，`from` 与 `to` 是实物贴签迁移，不表示屏幕内容。 `label` 与 `slot` 不能互相推出。

## 本地设备通讯

合成设备可在不同终端独立运行。同一资料可拆成各自的 JSON 文件，保留所需的来件流。默认监听 127.0.0.1 的临时端口，启动时输出端口 JSON。第二个参数可指定本地端口。

    node tools/device-station.mjs inputs.json
    npm test

从 GET /events 读取来件，以 stream 标明资料顶层的数组名。after 是已读取条数，从 0 开始，limit 为本页最多读多少条。该端点返回 stream、items、next、complete。items 每项有 offset 和原 event。偏移用于重复读取，不是设备动作号或时间。

向 POST /commands 发送 JSON，包含请求 id 和 data。替身把原始来件输出到标准输出，用 HTTP 202 及同一个 id 回复 received。这只是传输收讫；设备实况和动作结果以各业务来件为准。
