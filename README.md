<div align="center">

<img src="docs/logo.png" alt="Usta Aka" width="128" />

# Usta Aka MCP

**Мост между ИИ-ассистентами и инженерными программами.**

Подключает Claude, ChatGPT, Gemini и другие ИИ к вашим рабочим программам —
чтобы ассистент читал модель, строил, считал и оформлял прямо в них.

[![Release](https://img.shields.io/github/v/release/yone9/usta-aka-dasturi?label=версия&color=2ea44f)](https://github.com/yone9/usta-aka-dasturi/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/yone9/usta-aka-dasturi/total?label=загрузок&color=0969da)](https://github.com/yone9/usta-aka-dasturi/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?logo=dotnet&logoColor=white)
[![License](https://img.shields.io/badge/лицензия-бесплатно%20для%20работы-blue)](LICENSE)

</div>

---

## 📥 Установка

1. Скачайте **[UstaAka-MCP-setup.zip](https://github.com/yone9/usta-aka-dasturi/releases/latest)** из раздела **Releases**.
2. Распакуйте архив в любую папку.
3. Запустите **`setup.cmd`**.
4. Откроется окно Usta Aka — дальше по подсказкам.

> При установке программа сама находит установленные на компьютере ИИ-ассистенты (Claude, Codex, Gemini и другие) и подключается к ним.

## 🧩 Поддерживаемые программы

| Область | Программы |
|---|---|
| **BIM / 3D** | Autodesk Revit, Archicad, Renga, Tekla Structures, SketchUp, Navisworks |
| **CAD** | AutoCAD, nanoCAD, BricsCAD, ZWCAD, MicroStation |
| **Расчёт** | LIRA-SAPR, SCAD, SAP2000 / ETABS, Autodesk Robot, Dlubal RFEM / RSTAB, STAAD.Pro, САПФИР, МОНОМАХ |
| **3D и визуализация** | Rhino + Grasshopper, 3ds Max, Blender, Advance Steel |
| **Офис** | Excel, Word, PowerPoint |

> Нужна сама программа, установленная на компьютере. Отдельные SDK не требуются — Usta Aka подключается к уже установленным программам.

## ⚙️ Требования

- Windows 10 или 11
- .NET Framework 4.8
- Программы, с которыми хотите работать (например, Revit 2026)

## 🤖 Как это работает

Usta Aka запускается как MCP-сервер. ИИ-ассистент обращается к нему, а он выполняет
действия внутри инженерной программы: читает элементы и параметры, строит и правит
модель, считает, делает спецификации и оформление, снимает скриншоты видов.

## 📄 Лицензия

Пользоваться можно **бесплатно**, в том числе в коммерческой работе.
**Нельзя** продавать, перепродавать или выдавать программу за свою.
Подробнее — в файле [LICENSE](LICENSE).

---

<div align="center">
<sub>Usta Aka — a bridge between AI assistants and engineering software: Revit, AutoCAD, Tekla, Archicad, Rhino, Blender, LIRA, RFEM and more. Windows · .NET Framework 4.8 · free to use, not for resale.</sub>
</div>