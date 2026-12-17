---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowLocalGraph":true,"dg-note-properties":{}}
---


# نقشه جامع زنجیره ارزش نیمه‌هادی
```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'fontSize': '14px', 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#94a3b8', 'clusterBkg': '#0f172a', 'clusterBorder': '#334155'}}}%%
graph LR
subgraph upstream["۱. بالادست: ابزار، تجهیزات و مواد"]
direction TB
IP["طراحی و IP<br/>• Arm Holdings<br/>• Synopsys<br/>• Cadence"]
EQ["تجهیزات و لیتوگرافی<br/>• ASML<br/>• Applied Materials<br/>• Lam Research<br/>• KLA • Tokyo Electron"]
MAT["مواد خام و ویفر<br/>• Shin-Etsu<br/>• SUMCO"]
end

subgraph midstream["۲. میان‌دست: ساخت و بسته‌بندی"]
direction TB
FOUNDRY["ریخته‌گری (Foundry)<br/>• TSMC<br/>• Samsung Foundry<br/>• Intel Foundry"]
PKG["بسته‌بندی و حافظه<br/>• ASE Group<br/>• SK Hynix<br/>• Micron"]
end

subgraph downstream["۳. پایین‌دست: تراشه‌سازان و مصرف‌کنندگان نهایی"]
direction TB
FABLESS["طراحان بدون کارخانه (Fabless)<br/>• NVIDIA<br/>• Apple<br/>• Qualcomm<br/>• AMD<br/>• Broadcom • Marvell"]
SYSTEMS["سیستم‌ها و ابری (Cloud & OEM)<br/>• Microsoft<br/>• Google<br/>• Meta<br/>• Cisco Systems"]
end

upstream ==> midstream
midstream ==> downstream
