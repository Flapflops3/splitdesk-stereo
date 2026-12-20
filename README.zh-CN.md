<p align="center"><strong>简体中文</strong>　·　<a href="README.ja.md">日本語</a>　·　<a href="README.md">English</a></p>

![SplitDesk Stereo · 一对扬声器](.github/cover.png)

**SplitDesk Stereo** 让两台设备组成一对立体声音箱。把运行 Moonlight 的设备放在左边，Windows 电脑放在右边。音乐的左声道通过 Sunshine 送到左侧设备，右声道留给电脑扬声器

**[下载 Windows x64 安装包](https://github.com/Flapflops3/splitdesk-stereo/releases/latest)**　·　[安装与排错](docs/SETUP.zh-CN.md)　·　[英文安装指南](docs/SETUP.md)　·　[四秒立体声测试音](./Test%20stereo.wav?raw=true)

![调音台上的左右声道推子与六段均衡器](docs/mixer.png)

胡桃木纹面板上的两路推子可以分别调节左右音量，每侧也能单独静音。图中 **Nova** 和 **Atlas** 是示例设备名。首次启动时填入左侧 Moonlight 设备的名称，右侧默认使用 Windows 主机名。两侧名称都能在 **Devices** 里修改。调音台界面为英文

## 五步上手

1. 在 Windows x64 主机上准备支持 `external_audio` 的 Sunshine，和 Moonlight 客户端完成配对。安装标准版 VB-CABLE，并准备一个独立的串流播放端点。实测使用的是 **Steam Streaming Speakers**
2. 下载版本页中的 **SplitDesk-Stereo-Windows-x64.zip**，完整解压后双击 `Install.cmd`。首次安装会联网下载 Python 和依赖，并创建桌面快捷方式
3. 打开 **Devices**，填写两侧设备名，选好 VB-CABLE 的播放端和录制端、左声道串流端点以及右侧实体扬声器。保存后，按照[安装指南](docs/SETUP.zh-CN.md)将生成的两行配置写入 Sunshine，重启对应的 Sunshine 实例
4. 用 Moonlight 连接这台主机并开始串流，在电脑调音台点击 **Start split**。音乐播放器保持使用 Windows 的默认输出
5. 播放[四秒测试音](./Test%20stereo.wav?raw=true)，把两侧调到相近的响度。结束时点击 **Stop split** 恢复 Windows 输出。仅关闭调音台窗口或断开串流不会恢复输出

## 核对声道和延迟

先调低两侧音量。左侧应先响两声短高音，右侧随后响一声较长的低音。也可以先戴耳机播放原始测试文件，熟悉声音的顺序

```mermaid
flowchart LR
    A["Windows 应用或本地分轨"] --> B["VB-CABLE"]
    B --> C["六段均衡器"]
    C -->|"左声道"| D["串流播放端点"]
    D --> E["Sunshine"]
    E --> F["左侧 Moonlight 设备"]
    C -->|"右声道 · 可调延迟"| G["右侧 Windows 实体扬声器"]
```

建议从 **35 ms** 的右声道主机延迟开始。用单声道节拍试听，若电脑声音先到就加大延迟，后到则减小。每次先点 **Stop split**，在 **Devices** 里调整 **Right channel delay**，保存后再点 **Start split**。网络延迟、客户端解码和扬声器摆位都会影响同步

## 音色与音轨

| 预设 | 听感与用途 |
| --- | --- |
| Flat | 保持平直响应，适合比较录音和两侧音量 |
| Jazz | 轻抬低中频和高频，保留贝斯厚度与镲片细节 |
| Pop | 加强低频律动，略收低中频，让主唱更靠前 |
| Rock | 增强底鼓和吉他的力度，轻收最高频 |
| Vocal | 减少低频遮盖，让对白和歌词更清楚 |

六段均衡器在分声道之前处理声音，通过自动衰减为提升的频段留出余量。选好预设后，仍可以分别调整六个频段

**Track Mixer** 支持本地多音轨文件，也可导入从同一时间点开始的人声和乐器分轨。普通立体声文件按原有的左右声道播放

## 适用范围

输出为 **2.0 立体声**。最初的实机试听使用一台 Windows 笔记本和一台 iPad，其他 Moonlight 客户端可按相同的音频路径自行验证。副屏显示、VPN 和 Apple Music 账号设置仍由各自的应用管理

[GPL-3.0-only](LICENSE) · [第三方素材与依赖](NOTICE.md)

<p align="right"><a href="https://github.com/Flapflops3"><img src="./.github/flapflops-signature.png" width="128" alt="Flapflops"></a></p>
