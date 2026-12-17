---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowLocalGraph":true,"dg-note-properties":{}}
---


# نقشه جامع زنجیره ارزش نیمه‌هادی
```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '16px', 'primaryColor': '#ffffff', 'primaryBorderColor': '#2563eb', 'primaryTextColor': '#0f172a', 'lineColor': '#475569', 'clusterBkg': '#f1f5f9', 'clusterBorder': '#cbd5e1'}}}%%
graph LR
subgraph IP_EDA["مالکیت فکری و نرم‌افزار"]
ARM["Arm Holdings"]
SNPS["Synopsys"]
CDNS["Cadence"]
end

subgraph Equipment["تجهیزات و لیتوگرافی"]
ASML["ASML"]
AMAT["Applied Materials"]
LRCX["Lam Research"]
KLAC["KLA"]
TEL["Tokyo Electron"]
end

subgraph Materials["مواد اولیه و شیمیایی"]
ShinEtsu["Shin-Etsu"]
SUMCO["SUMCO"]
end

subgraph Manufacturing["تولید و ریخته‌گری"]
TSMC["TSMC"]
Samsung["Samsung Foundry"]
Intel["Intel Foundry"]
end

subgraph Packaging["بسته‌بندی و حافظه"]
ASE["ASE Group"]
SKHynix["SK Hynix"]
Micron["Micron"]
end

subgraph Fabless["طراحی و فابلس"]
NVDA["NVIDIA"]
QCOM["Qualcomm"]
AVGO["Broadcom"]
AMD["AMD"]
MRVL["Marvell"]
AAPL["Apple"]
end

subgraph Systems["سیستم‌ها و ابری"]
MSFT["Microsoft"]
GOOGL["Google"]
META["Meta"]
CSCO["Cisco Systems"]
end

ASML --> TSMC
ASML --> Samsung
ASML --> Intel
AMAT --> TSMC
LRCX --> TSMC
TEL --> TSMC
KLAC --> TSMC

ShinEtsu --> TSMC
SUMCO --> TSMC

SNPS --> Fabless
CDNS --> Fabless
ARM --> NVDA
ARM --> QCOM
ARM --> AAPL
ARM --> MRVL

TSMC --> NVDA
TSMC --> AMD
TSMC --> AAPL
TSMC --> QCOM
TSMC --> AVGO
TSMC --> MRVL

SKHynix --> NVDA
Micron --> NVDA
ASE --> TSMC

NVDA --> MSFT
NVDA --> GOOGL
NVDA --> META
AVGO --> CSCO
MRVL --> CSCO
