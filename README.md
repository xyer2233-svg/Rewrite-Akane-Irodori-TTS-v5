# Rewrite 千里朱音 | Irodori-TTS v5 Small LoRA

《Rewrite》千里朱音的日语语音合成实验。非官方同人项目，与 Key、喜多村英梨及上游开发者无隶属关系。合成语音并非声优本人录制。

## 声明与使用边界

本项目为个人制作的非官方同人实验。原作《Rewrite》及角色相关权利归原权利方所有，千里朱音的原配音为喜多村英梨。项目未提供声优本人或权利方的授权证明，公开下载不代表获得其许可、认可或背书。

本次只分发 LoRA 权重、必要配置和文档。**不含游戏原版干声、参考音频、合成音频、训练集或完整基础模型。**

- 仅供非商业技术交流及同人创作。禁止商业使用、冒充声优本人、误导他人或用于欺诈、骚扰等用途。
- 请先阅读[上游模型卡的使用限制](https://huggingface.co/Aratako/Irodori-TTS-v5-Small#license--ethical-restrictions)。上游明确要求克隆或模仿个人声音须取得本人明确同意。请在使用前取得相应许可。非商用和标注出处不能替代授权。
- 公开合成内容时请显著标注「AI 合成语音」，不得暗示系声优本人录制或官方作品。
- 如权利方有异议，请通过本仓库 Issues 联系发布者处理。请勿在公开留言中上传个人证件等敏感信息。

## 下载

从 [GitHub Releases](https://github.com/xyer2233-svg/Rewrite-Akane-Irodori-TTS-v5/releases) 下载文件名含 step450 的 ZIP。GitHub 自动生成的 Source code 压缩包不含权重。

## 版本

使用 [Aratako/Irodori-TTS-v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small) 微调 750 步，圣诞短片选用了第 450 步的 LoRA。Rank 16，Alpha 32。包内仅提供适配器与配置，不含基础模型、游戏音频、训练数据或优化器状态。

## 本地使用

1. 依照 [Irodori-TTS 安装说明](https://github.com/Aratako/Irodori-TTS) 配置环境。
2. 将解压后的 Akane-450 目录放在 infer.py 同级。准备有权使用的参考音频 reference.wav。
3. 在上游项目根目录运行以下示例。请将参考音频替换为自己的授权素材。音色和语气会随参考音频、随机种子及推理设置变化。

~~~bash
uv run --no-sync python infer.py --hf-checkpoint Aratako/Irodori-TTS-v5-Small --lora-adapter Akane-450 --ref-wav reference.wav --text "メリークリスマス。……まあ、たまには夜更かしもいいんじゃない？" --output-wav akane.wav
~~~

## 校验

SHA256SUMS.txt 记录了两个适配器文件的 SHA-256。请保持两个文件在同一目录。加载时选择目录，并显式指定 v5 Small 基座。
