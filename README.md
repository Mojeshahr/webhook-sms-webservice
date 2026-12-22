<div align="center">

<a href="https://payam-resan.com">
  <img src=".github/assets/logo.svg" width="64" height="64" alt="پیام رسان">
</a>

<h1>وب‌هوک پیام رسان</h1>

راهنمای اتصال و یکپارچه‌سازی وب‌هوک <a href="https://payam-resan.com"><b>پنل پیامکی پیام رسان</b></a>

[![License](https://img.shields.io/badge/license-MIT-6e7781)](LICENSE)

<b>فارسی</b> · <a href="README.en.md">English</a>

</div>

<sub>دنبال نمونه‌کد زبان خودتان هستید؟ مخزن‌های دیگر را در
[github.com/Mojeshahr](https://github.com/Mojeshahr) ببینید.</sub>

---

## شروع سریع

برای تنظیم وب‌هوک پیامک ورودی، [راهنمای اتصال](docs/connection.md) را بخوانید.
در فرم وب‌هوک می‌توانید روش GET یا POST، فراخوانی وب‌هوک پیش‌فرض در کنار
وب‌هوک اختصاصی خط، قالب بدنه POST و هدرهای سفارشی را تنظیم کنید. توضیح هر گزینه در
[راهنمای تنظیمات پنل](docs/panel-settings.md) آمده است.

برای دیدن خروجی قالب، هدرها و یک نمونه دستور cURL،
[راهنمای شبیه‌ساز](docs/simulator.md) را بخوانید.
سه [نمونه درخواست GET و POST](docs/request-examples.md) نیز محل داده‌ها در
پارامترهای نشانی، بدنه JSON و هدر سفارشی را نشان می‌دهند.

برای طراحی و آزمون گیرنده، از [راهنمای یکپارچه‌سازی](docs/integration.md) و
[راهنمای استفاده](docs/usage.md) کمک بگیرید. این راهنماها روش احراز اصالت،
قالب کامل درخواست، پاسخ پذیرش یا زمان‌بندی تلاش مجدد را تعریف نمی‌کنند؛ برای
اتصال عملیاتی، مشخصات این موارد را از [پشتیبانی](https://payam-resan.com) دریافت کنید.

## متغیرهای پیامک ورودی

متغیرهای پیام ورودی در پنل، `{inboxId}`، `{senderNumber}`، `{receiverNumber}`،
`{body}` و `{receivedAt}` هستند. این متغیرها کلیدهای اجباری درخواست نیستند.
نمونه قالب بدنه در [راهنمای تنظیمات پنل](docs/panel-settings.md) آمده است.
برای آزمایش گیرنده، دستور cURL نمایش‌داده‌شده در شبیه‌ساز را کپی و اجرا کنید.

## ساختار

<div dir="rtl">

| مسیر | چیست |
|---|---|
| [docs/connection.md](docs/connection.md) | پیش‌نیازها و مراحل آماده‌سازی اتصال |
| [docs/integration.md](docs/integration.md) | طراحی دریافت و پردازش رویداد |
| [docs/usage.md](docs/usage.md) | آزمون، بهره‌برداری و عیب‌یابی |
| [docs/panel-settings.md](docs/panel-settings.md) | فیلدهای فرم وب‌هوک و متغیرهای پیامک ورودی |
| [docs/simulator.md](docs/simulator.md) | شبیه‌ساز، نمونه قالب و درخواست آزمایشی |
| [docs/request-examples.md](docs/request-examples.md) | نمونه‌های GET و POST با و بدون هدر سفارشی |
| [examples/](examples/README.md) | راهنمای استفاده از دستور cURL شبیه‌ساز |
| [CONTRIBUTING.md](CONTRIBUTING.md) | راهنمای مشارکت در مستندات و نمونه‌ها |

</div>

راهنماها نسخه انگلیسی هم دارند.

## مستندات و پشتیبانی

برای مستندات بیشتر به [مرکز مستندات پیام رسان](https://docs.payam-resan.com)
مراجعه کنید. پرسش‌های مربوط به حساب یا اتصال را با
[پشتیبانی](https://payam-resan.com) مطرح کنید.

## مجوز

منتشرشده با مجوز MIT. متن کامل در [LICENSE](LICENSE).

<br>
<div align="center">
  <sub>
    <img src=".github/assets/logo.svg" width="16" height="16" alt="" align="top">
    &nbsp;<b>پنل پیامکی پیام رسان - موج شهر</b>&nbsp;
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/mojeshahr-dark.svg">
      <img src=".github/assets/mojeshahr-light.svg" width="16" height="16" alt="" align="top">
    </picture>
  </sub>
  <br>
  <sub>
    <a href="https://payam-resan.com">payam-resan.com</a>
    &nbsp;·&nbsp;
    <a href="https://mojeshahr.ir">mojeshahr.ir</a>
  </sub>
</div>
