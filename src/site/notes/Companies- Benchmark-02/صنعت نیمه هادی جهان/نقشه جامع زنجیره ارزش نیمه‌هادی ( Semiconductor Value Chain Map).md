---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowLocalGraph":true,"dg-note-properties":{}}
---


# نقشه جامع زنجیره ارزش نیمه‌هادی
```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'darkMode': true, 'background': 'transparent', 'fontSize': '16px', 'fontFamily': 'Vazirmatn, Tahoma, sans-serif', 'primaryColor': '#1e293b', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#38bdf8', 'lineColor': '#94a3b8', 'clusterBkg': '#0f172a', 'clusterBorder': '#334155'}}}%%
graph TD
classDef comp fill:#1e293b,stroke:#38bdf8,stroke-width:1.5px,color:#ffffff;
classDef nodeDark fill:#111827,stroke:#64748b,stroke-width:1px,color:#f8fafc;

subgraph S1["۱. مالکیت فکری و نرم‌افزار طراحی (IP & EDA)"]
ARM["Arm Holdings"]:::comp
SNPS["Synopsys"]:::nodeDark
CDNS["Cadence"]:::nodeDark
end

subgraph S2["۲. تجهیزات ساخت و مواد خام"]
ASML["ASML"]:::comp
AMAT["Applied Materials"]:::nodeDark
LRCX["Lam Research"]:::nodeDark
ShinEtsu["Shin-Etsu"]:::nodeDark
end

subgraph S3["۳. ساخت و ریخته‌گری (Foundry)"]
TSMC["TSMC"]:::comp
Samsung["Samsung Foundry"]:::nodeDark
Intel["Intel Foundry"]:::nodeDark
end

subgraph S4["۴. بسته‌بندی پیشرفته و حافظه"]
SKHynix["SK Hynix"]:::nodeDark
Micron["Micron"]:::nodeDark
ASE["ASE Group"]:::nodeDark
end

subgraph S5["۵. طراحان بدون کارخانه (Fabless)"]
NVDA["NVIDIA"]:::comp
AAPL["Apple"]:::nodeDark
QCOM["Qualcomm"]:::nodeDark
AMD["AMD"]:::nodeDark
AVGO["Broadcom"]:::comp
end

subgraph S6["۶. سیستم‌ها و مشتریان ابری (Cloud & OEM)"]
MSFT["Microsoft"]:::nodeDark
GOOGL["Google"]:::nodeDark
META["Meta"]:::nodeDark
CSCO["Cisco Systems"]:::comp
end

%% لیتوگرافی و تجهیزات به فاندری‌ها
ASML --> TSMC
ASML --> Samsung
ASML --> Intel
AMAT --> TSMC
LRCX --> TSMC
ShinEtsu --> TSMC

%% معماری و ابزارها به طراحان
ARM --> NVDA
ARM --> AAPL
ARM --> QCOM
SNPS --> NVDA
CDNS --> NVDA

%% ریخته‌گری و حافظه به طراحان
TSMC --> NVDA
TSMC --> AAPL
TSMC --> AMD
TSMC --> QCOM
TSMC --> AVGO
SKHynix -. HBM .-> NVDA
Micron -. Memory .-> NVDA
ASE -. Packaging .-> TSMC

%% طراحان به مصرف‌کنندگان نهایی
NVDA --> MSFT
NVDA --> GOOGL
NVDA --> META
AVGO --> CSCO

%% لینک به صفحات موجود
click ARM "/companies-benchmark-02/snet-nymh-hady-jhan/malkyt-fkry-semiconductor-ip/arm-holdings/" "مشاهده یادداشت Arm Holdings"
