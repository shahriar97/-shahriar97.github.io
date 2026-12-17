---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowLocalGraph":true,"dg-note-properties":{}}
---


# نقشه جامع زنجیره ارزش نیمه‌هادی
```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'fontSize': '13px', 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#64748b', 'clusterBkg': '#0f172a', 'clusterBorder': '#334155'}}}%%
graph TD
subgraph S1["۱. مالکیت فکری و ابزار طراحی"]
ARM["Arm Holdings"]
SNPS["Synopsys"]
CDNS["Cadence"]
end

subgraph S2["۲. تجهیزات و مواد اولیه"]
ASML["ASML"]
AMAT["Applied Materials"]
LRCX["Lam Research"]
ShinEtsu["Shin-Etsu"]
end

subgraph S3["۳. ساخت و ریخته‌گری"]
TSMC["TSMC"]
Samsung["Samsung"]
Intel["Intel"]
end

subgraph S4["۴. بسته‌بندی و حافظه"]
ASE["ASE Group"]
SKHynix["SK Hynix"]
Micron["Micron"]
end

subgraph S5["۵. طراحان بدون کارخانه (Fabless)"]
NVDA["NVIDIA"]
AAPL["Apple"]
QCOM["Qualcomm"]
AMD["AMD"]
AVGO["Broadcom"]
end

subgraph S6["۶. مشتریان نهایی و ابری"]
MSFT["Microsoft"]
GOOGL["Google"]
META["Meta"]
CSCO["Cisco"]
end

%% روابط بالادست به تولید
ASML --> TSMC
AMAT --> TSMC
LRCX --> TSMC
ShinEtsu --> TSMC
ASML --> Samsung
ASML --> Intel

%% ابزارها به طراحان
ARM --> NVDA
ARM --> AAPL
ARM --> QCOM
SNPS --> NVDA
CDNS --> NVDA

%% تولید و حافظه به طراحان
TSMC --> NVDA
TSMC --> AAPL
TSMC --> AMD
TSMC --> QCOM
TSMC --> AVGO
SKHynix --> NVDA
Micron --> NVDA
ASE --> TSMC

%% طراحان به سیستم‌ها
NVDA --> MSFT
NVDA --> GOOGL
NVDA --> META
AVGO --> CSCO
