<img src="https://github.com/chinese-zodiac-dev/.github/raw/main/profile/images/zodiac.svg" width="100%" alt="十二生肖：鼠牛虎兔龙蛇马羊猴鸡狗猪">

一个生肖，一个工具。

<a href="https://github.com/chinese-zodiac-dev/downloads"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/chinese-zodiac-dev/.github/raw/main/profile/images/rooster-dark.svg"><img src="https://github.com/chinese-zodiac-dev/.github/raw/main/profile/images/rooster-light.svg" width="360" alt="rooster：看好几台 Linux 机器的监控，测试中"></picture></a>

## 安装 rooster-agent

装在每台 Linux 机器上，采集 CPU、内存、温度、硬盘健康、流量、容器和系统服务，用命令查看。支持 Debian 和 Ubuntu，amd64 和 arm64。

```bash
sudo curl -fsSLo /etc/apt/keyrings/zodiac.asc https://chinese-zodiac-dev.github.io/downloads/key.asc
echo "deb [signed-by=/etc/apt/keyrings/zodiac.asc] https://chinese-zodiac-dev.github.io/downloads stable main" | sudo tee /etc/apt/sources.list.d/zodiac.list
sudo apt update && sudo apt install rooster-agent
rooster-agent status
```

升级、卸载和反馈问题，见 [downloads](https://github.com/chinese-zodiac-dev/downloads)。
