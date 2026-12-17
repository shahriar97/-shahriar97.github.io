---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowLocalGraph":true,"dg-note-properties":{}}
---


# نقشه جامع زنجیره ارزش نیمه‌هادی
```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'fontSize': '13px', 'primaryColor': '#1e293b', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#38bdf8', 'lineColor': '#64748b', 'clusterBkg': '#090d16', 'clusterBorder': '#334155'}}}%%
graph TD
subgraph S1["مالکیت فکری و ابزار طراحی"]
ARM["Arm Holdings"]
SNPS["Synopsys"]
CDNS["Cadence"]
end

subgraph S2["تجهیزات و مواد خام"]
ASML["ASML"]
AMAT["Applied Materials"]
ShinEtsu["Shin-Etsu"]
end

subgraph S3["تولید و ریخته‌گری"]
TSMC["TSMC"]
Samsung["Samsung Electronics"]
Intel["Intel"]
end

subgraph S4["بسته‌بندی و حافظه"]
SKHynix["SK Hynix"]
Micron["Micron"]
ASE["ASE Group"]
end

subgraph S5["طراحی تراشه (Fabless)"]
NVDA["NVIDIA"]
AAPL["Apple"]
QCOM["Qualcomm"]
AMD["AMD"]
AVGO["Broadcom"]
end

subgraph S6["سیستم‌ها و مصرف‌کنندگان"]
MSFT["Microsoft"]
CSCO["Cisco Systems"]
end

%% اتصالات زنجیره ارزش
ASML --> TSMC
AMAT --> TSMC
ShinEtsu --> TSMC
ASML --> Samsung
ASML --> Intel

ARM --> NVDA
ARM --> AAPL
ARM --> QCOM
SNPS --> NVDA
CDNS --> NVDA

TSMC --> NVDA
TSMC --> AAPL
TSMC --> AMD
TSMC --> QCOM
TSMC --> AVGO

SKHynix --> NVDA
Micron --> NVDA
ASE --> TSMC

NVDA --> MSFT
AVGO --> CSCO

%% لینک‌های فعال به یادداشت‌های سایت
click ARM "/companies-benchmark-02/snet-nymh-hady-jhan/malkyt-fkry-semiconductor-ip/arm-holdings/" "رفتن به صفحه Arm Holdings"
click TSMC "/companies-benchmark-02/snet-nymh-hady-jhan/tsmc/" "رفتن به صفحه TSMC"
click NVDA "/companies-benchmark-02/snet-nymh-hady-jhan/nvidia/" "رفتن به صفحه NVIDIA"
click ASML "/companies-benchmark-02/snet-nymh-hady-jhan/asml/" "رفتن به صفحه ASML"
click CSCO "/companies-benchmark-02/snet-nymh-hady-jhan/cisco-systems/" "رفتن به صفحه Cisco"
