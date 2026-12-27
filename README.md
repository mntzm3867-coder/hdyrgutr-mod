# hdyrgutr

مود ماين كرافت (Forge 1.20.1 — قالب MDK الرسمي (ForgeGradle 7)) لنسخة 1.20.1 — بُني عبر ModForge v9.

## الميزات (4)

- **opt_gwweapon** — gwweapon
- **yj_sword** — yjweapon
- **health_bar** — healthbar
- **lucky_block** — بلوك

## معلومات تقنية

- **Mod ID**: `hdyrgutr`
- **Package**: `com.example.hdyrgutr`
- **Minecraft**: `1.20.1`
- **Forge**: `47.4.32` (قالب MDK الرسمي ForgeGradle 7)
- **Java**: 17 (تشغيل) / JDK 17 (البناء)

## البناء يدوياً

```bash
./gradlew build
```
الملف الجاهز للتوزيع يكون في `build/libs/hdyrgutr-1.0.0.jar` (ناتج renameJar — تجاهل `-unobfuscated`).

## التثبيت

1. ثبّت [Forge 1.20.1](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html) من المثبت الرسمي.
2. ضع ملف هذا المود داخل مجلد `mods` — المود الأصلي (Yujian Craft / God Wand) مضمَّن داخل الجرة تلقائياً (Jar-in-Jar) ويُسحب وقت البناء من Curse Maven.
