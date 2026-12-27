# دليل تثبيت المود — hdyrgutr

أُنشئ هذا الدليل تلقائياً عبر ModForge في 27‏/12‏/2026، 10:36:08 ص.

## البيانات
- **اسم المود**: hdyrgutr (hdyrgutr)
- **إصدار ماين كرافت المطلوب**: Java Edition 1.20.1
- **رابط تحميل الـ jar**: -

## 1) ثبّت Forge 1.20.1
استخدم المثبت الرسمي فقط: <https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html>
شغّل المثبت واختر Install client ثم افتح اللانشر واختر ملف تعريف forge.

## 2) ضع ملف المود في مجلد mods
## 3) افتح مجلد mods
| النظام | المجلد |
| --- | --- |
| Windows | `%appdata%\.minecraft\mods` (اكتبها في شريط عنوان مستكشف الملفات) |
| macOS | `~/Library/Application Support/minecraft/mods` |
| Linux | `~/.minecraft/mods` |

## 4) شجرة المجلدات (نصياً)
```
.minecraft
└─ mods
   └─ hdyrgutr-1.0.0.jar   ← ملف المود من الرابط أعلاه (المود الأصلي مضمَّن Jar-in-Jar — لا حاجة لملفات أخرى)
```

## 5) شغّل اللعبة
اختر ملف التعريف forge-1.20.1 في اللانشر ثم ابدأ لعبة جديدة — المود يظهر في شاشة Mods داخل اللعبة.

---
ملاحظة: ضع ملف jar النهائي فقط (ناتج renameJar — بدون -unobfuscated) ولا تفتح الملف بنفسك — ضعه كما هو داخل مجلد mods.
