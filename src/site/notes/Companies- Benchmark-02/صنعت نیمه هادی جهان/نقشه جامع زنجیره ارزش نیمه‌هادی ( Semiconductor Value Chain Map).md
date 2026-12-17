---
{"dg-publish":true,"permalink":"/companies-benchmark-02/snet-nymh-hady-jhan/nqshh-jame-znjyrh-arzsh-nymh-hady-semiconductor-value-chain-map/","tags":["Benchmark","Overview","Semiconductor"],"dgShowLocalGraph":true,"dg-note-properties":{"tags":["Benchmark","Overview","Semiconductor"]}}
---


# نقشه جامع اکوسیستم و زنجیره تأمین نیمه‌هادی

این صفحه نمای کلی وابستگی‌ها، مشتریان و لایه‌های مختلف صنعت نیمه‌هادی را نشان می‌دهد.

---

## ۱. نمودار خوشه‌ای روابط و وابستگی‌ها (Ecosystem Flowchart)
```mermaid
flowchart TD
%% لایه مالکیت فکری و ابزار
subgraph IP_EDA [مالکیت فکری و معماری]
ARM["[[Arm Holdings]]"]
end

%% لایه تجهیزات و مواد اولیه
subgraph Equipment [تجهیزات و لیتوگرافی]
ASML["[[ASML]]"]
end

%% لایه تولید و ریخته‌گری (Foundry)
subgraph Foundry [تولید تراشه / فاندری]
TSMC["[[TSMC]]"]
end

%% لایه طراحی بدون کارخانه (Fabless)
subgraph Fabless [طراحان بدون کارخانه]
NVDA["[[NVIDIA]]"]
QCOM["[[Qualcomm]]"]
AVGO["[[Broadcom]]"]
MRVL["[[Marvell Technology]]"]
end

%% لایه سیستم و تجهیزات نهایی
subgraph Systems [تجهیزات شبکه و دیتا سنتر]
CSCO["[[Cisco Systems]]"]
end

%% جریان ارتباطات و وابستگی‌ها
ASML -->|تأمین ماشین‌های EUV/DUV| TSMC
ARM -->|لایسنس معماری پردازنده| NVDA
ARM -->|لایسنس معماری پردازنده| QCOM
ARM -->|لایسنس هسته‌ها| MRVL

TSMC -->|تولید ویفر و تراشه| NVDA
TSMC -->|تولید ویفر| QCOM
TSMC -->|تولید تراشه‌های ارتباطی| AVGO
TSMC -->|تولید چیپ‌های سفارشی| MRVL

AVGO -->|تأمین چیپ‌های سوئیچینگ| CSCO
MRVL -->|تأمین پردازنده‌های شبکه| CSCO
