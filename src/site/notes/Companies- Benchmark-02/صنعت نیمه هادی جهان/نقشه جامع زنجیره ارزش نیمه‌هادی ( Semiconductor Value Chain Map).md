---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","dgShowBacklinks":true,"dgShowLocalGraph":true,"dg-note-properties":{}}
---

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true, 'background': 'transparent' }}}%%
graph TD
classDef comp fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
classDef nodeDark fill:#1e293b,stroke:#64748b,stroke-width:1.5px,color:#f8fafc;

subgraph S1["۱. مالکیت فکری (IP/EDA)"]
ARM["Arm Holdings"]:::comp
SNPS["Synopsys"]:::nodeDark
CDNS["Cadence"]:::nodeDark
end

subgraph S2["۲. تجهیزات و مواد"]
ASML["ASML"]:::comp
AMAT["Applied Materials"]:::nodeDark
LRCX["Lam Research"]:::nodeDark
ShinEtsu["Shin-Etsu"]:::nodeDark
end

subgraph S3["۳. ساخت (Foundry)"]
TSMC["TSMC"]:::comp
Samsung["Samsung Foundry"]:::nodeDark
Intel["Intel Foundry"]:::nodeDark
end

subgraph S4["۴. بسته‌بندی و حافظه"]
SKHynix["SK Hynix"]:::nodeDark
Micron["Micron"]:::nodeDark
ASE["ASE Group"]:::nodeDark
end

subgraph S5["۵. طراحان (Fabless)"]
NVDA["NVIDIA"]:::comp
Apple["Apple"]:::nodeDark
Qualcomm["Qualcomm"]:::nodeDark
AMD["AMD"]:::nodeDark
Broadcom["Broadcom"]:::nodeDark
end

subgraph S6["۶. مشتریان نهایی"]
Microsoft["Microsoft"]:::nodeDark
Google["Google"]:::nodeDark
Meta["Meta"]:::nodeDark
Cisco["Cisco Systems"]:::nodeDark
end

ASML --> TSMC
ASML --> Samsung
ASML --> Intel
AMAT --> TSMC
AMAT --> Samsung
AMAT --> Intel
LRCX --> TSMC
ShinEtsu --> TSMC
ShinEtsu --> Samsung

ARM -.-> Apple
ARM -.-> Qualcomm
ARM -.-> NVDA
SNPS -.-> NVDA
SNPS -.-> Apple
CDNS -.-> NVDA
CDNS -.-> Apple

TSMC --> NVDA
TSMC --> Apple
TSMC --> Qualcomm
TSMC --> AMD
TSMC --> Broadcom
Samsung --> Qualcomm

SKHynix -- HBM --> NVDA
Micron -- Memory --> NVDA
TSMC -- Packaging --> NVDA
ASE --> Qualcomm
ASE --> Broadcom

NVDA --> Microsoft
NVDA --> Google
NVDA --> Meta
Apple --> Microsoft
Broadcom --> Cisco

click ARM "/companies-benchmark-02/snet-nymh-hady-jhan/malkyt-fkry-semiconductor-ip/arm-holdings/"

style S1 fill:#172033,stroke:#3b82f6,stroke-width:1.5px,color:#93c5fd
style S2 fill:#172033,stroke:#3b82f6,stroke-width:1.5px,color:#93c5fd
style S3 fill:#172033,stroke:#3b82f6,stroke-width:1.5px,color:#93c5fd
style S4 fill:#172033,stroke:#3b82f6,stroke-width:1.5px,color:#93c5fd
style S5 fill:#172033,stroke:#3b82f6,stroke-width:1.5px,color:#93c5fd
style S6 fill:#172033,stroke:#3b82f6,stroke-width:1.5px,color:#93c5fd
```


| لایه زنجیره ارزش | شرکت‌های شاخص | نقش در اکوسیستم | وابستگی کلیدی |
| --- | --- | --- | --- |
| ۱. مالکیت فکری و EDA | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/مالکیت فکری( Semiconductor IP)/Arm Holdings\|Arm]], [[Synopsys\|Synopsys]], [[Cadence\|Cadence]] | طراحی معماری پایه و ابزارهای شبیه‌سازی مدارها | بنیاد طراحی برای شرکت‌های Fabless |
| ۲. تجهیزات و مواد خام | [[ASML\|ASML]], [[Applied Materials\|Applied Materials]], [[Lam Research\|Lam Research]], [[Shin-Etsu\|Shin-Etsu]] | انحصار لیتوگرافی پیشرفته EUV و تأمین ویفر | گلوگاه اصلی ریخته‌گری‌ها (Foundry) |
| ۳. ریخته‌گری و ساخت (Foundry) | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/ریخته گری(Foundry- تولید ویفر و ساخت فیزیکی تراشه)/TSMC\|TSMC]], [[Samsung Electronics\|Samsung]], [[Intel\|Intel]] | تولید فیزیکی ویفرها با لیتوگرافی‌های پیشرفته | وابسته به تجهیزات ASML؛ بازوی تولید Fablessها |
| ۴. حافظه و بسته‌بندی پیشرفته | [[SK Hynix\|SK Hynix]], [[Micron\|Micron]], [[ASE Group\|ASE Group]] | تأمین حافظه‌های HBM و بسته‌بندی پیشرفته CoWoS | گلوگاه نهایی‌سازی چیپ‌های هوش مصنوعی |
| ۵. طراحان بدون کارخانه (Fabless) | [[NVIDIA\|NVIDIA]], [[Apple\|Apple]], [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/AMD\|AMD]], [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/Qualcomm\|Qualcomm]], [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/Broadcom\|Broadcom]] | مهندسی پردازنده‌های AI، موبایل و شبکه | وابستگی کامل به TSMC و معماری Arm |
| ۶. مشتریان نهایی زیرساخت | [[Microsoft\|Microsoft]], [[Google\|Google]], [[Meta\|Meta]], [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/Cisco Systems\|Cisco Systems]] | خریداران کلاسترهای هوش مصنوعی و مراکز داده | وابسته به حجم عرضه انویدیا و برودکام |

### صفحات مرتبط با اکوسیستم:
[[Companies- Benchmark-02/صنعت نیمه هادی جهان/مالکیت فکری( Semiconductor IP)/Arm Holdings\|Arm Holdings]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/تجهیزات ساخت نیمه هادی(SME- WFE)/ASML.md\|ASML]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/تجهیزات ساخت نیمه هادی(SME- WFE)/Applied Materials.md\|Applied Materials]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/ریخته گری(Foundry- تولید ویفر و ساخت فیزیکی تراشه)/TSMC\|TSMC]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/NVIDIA.md\|NVIDIA]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/تولید کنندگان یکپارچه(IDMs) -حافظه و .../SK Hynix.md\|SK Hynix]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/تولید کنندگان یکپارچه(IDMs) -حافظه و .../Intel.md\|Intel]] | [[Samsung Electronics\|Samsung]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/Broadcom\|Broadcom]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/Qualcomm\|Qualcomm]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/AMD\|AMD]] | [[Companies- Benchmark-02/صنعت نیمه هادی جهان/طراحی بدون کارخانه(Fabless- طراحان تراشه و معماری)/Cisco Systems\|Cisco Systems]] | [[Companies- Benchmark-02/صفحه اصلی بنچمارک\|صفحه اصلی بنچمارک]]
.




