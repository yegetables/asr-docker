# Doubao Online + SenseVoice Offline OpenAI ASR Server

无 GPU、Linux amd64 可直接部署的 Docker 语音识别服务（单端口 `8000`）：
- **在线主引擎**：豆包输入法同款免费 WebSocket + Opus 流式协议（自动设备注册与失效重试）
- **离线热备引擎**：SenseVoiceSmall INT8 + Silero VAD（`sherpa-onnx` 纯 CPU 推理，支持直接挂载已有模型或在网页一键下载）
- **热备调度**：支持 `cloud`（在线优先，超时切离线）、`auto`（离线优先）、`hedge`（并行竞速）、`online`、`local`
- **豆包风格文字润色**：对接任意 OpenAI 兼容免费 LLM，去口头禅、口误改口修正、热词纠偏、补全标点
- **安全门禁**：Web 控制台与 OpenAI 接口统一校验 `docker-compose.yml` 中的 `ADMIN_SECRET`

## 快速启动

```bash
cp .env.example .env
# 编辑 .env，至少修改 ADMIN_SECRET
docker compose up -d --build
```

启动后访问 `http://<你的服务器IP>:8000`，输入 `ADMIN_SECRET` 即可进入管理台：
- 切换热备策略与超时阈值
- 配置在线模型参数与润色 LLM
- 一键下载或挂载离线 SenseVoiceSmall INT8 模型（也可以直接把本机 `sensevoice/models` 里的 `sensevoice-onnx/` 和 `silero/` 复制到 `./models/` 目录，免下载直接生效）
- 网页直接录音或上传音频测试

## OpenAI 客户端接入示例

```bash
curl http://127.0.0.1:8000/v1/audio/transcriptions \
  -H "Authorization: Bearer my-super-secret-key" \
  -F file=@test.wav \
  -F model=auto-polish \
  -F response_format=json
```

支持的 `model` 名称：
- `auto-polish` / `whisper-1`：按当前热备策略识别 + 文字润色
- `auto-raw`：按当前热备策略识别，不润色
- `doubao-polish` / `doubao-raw`：强制豆包在线
- `offline-polish` / `offline-raw`：强制本地 SenseVoice 离线
- `doubao-structured`：长语音结构化整理
