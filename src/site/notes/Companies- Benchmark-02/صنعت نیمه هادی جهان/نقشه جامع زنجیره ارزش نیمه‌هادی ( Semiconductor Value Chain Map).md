---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowLocalGraph":true,"dg-note-properties":{}}
---


# نقشه جامع زنجیره ارزش نیمه‌هادی
```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","primaryColor":"#eaf2ff","primaryTextColor":"#1f2937","primaryBorderColor":"#64748b","lineColor":"#64748b","clusterBkg":"#f8fafc","clusterBorder":"#94a3b8"}}}%%
graph TD
subgraph IP_EDA["مالکیت فکری و ابزار طراحی"]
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

subgraph Materials["مواد اولیه و ویفر"]
ShinEtsu["Shin-Etsu"]
SUMCO["SUMCO"]
end

subgraph Manufacturing["تولید و ریخته‌گری"]
TSMC["TSMC"]
Samsung["Samsung Foundry"]
Intel["Intel Foundry"]
end

subgraph Packaging["بسته‌بندی پیشرفته و حافظه"]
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

subgraph Systems["سیستم و دیتاسنتر"]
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
