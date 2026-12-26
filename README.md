# FORGENITY Mini

**A simple autonomous coding agent (agentic coding tool).** Give it a goal and it plans, reads and writes files, runs checks, sees the errors and fixes them in a loop.

[На български](#на-български) · [forgenity.com/mini](https://forgenity.com/mini)

> **Coming soon.** Mini is still in development and there is no download yet. This repository describes the project; the source code is not published here.

![FORGENITY Mini: the agent's plan and steps on the left, the finished page in Preview on the right](screenshot.webp)

*A real session: an invoice generator built with Mini and BgGPT.*

## How it works

1. **Build**: makes a plan, reads the project and writes the code.
2. **Verify**: runs a check to see whether it works.
3. **Fix**: if there is an error, reads it and corrects the code.
4. **Result**: tells you briefly what it did and what it checked.

## You stay in control

- Commands wait for your permission before they run.
- Every change shows up in Diff. Accept it or undo it with one click.
- You can message the agent while it works, or stop it at any time.

## A second look

- **Critic**: a different model reviews the code and screenshots of the page, on screen and in print.
- **Measuring**: Mini itself detects elements that stick out of their container.
- **Ideas**: suggestions for what to add. You pick what is worth doing.

## Details

- Windows app with an interface in Bulgarian, built with Tauri, Rust and React.
- Uses [BgGPT](https://models.bggpt.ai/) with your own API key, kept in Windows Credential Manager.
- Your files stay in your folder. BgGPT only receives what the task needs.

Models make mistakes, so review the changes before you accept them.

---

## На български

**Изчистен автономен coding агент.** Даваш му цел, а той сам планира, чете и пише файлове, пуска проверки, вижда грешките и се поправя в цикъл.

> **Очаквай скоро.** Mini още се разработва и няма версия за сваляне. Това репо описва проекта, изходният код не е публикуван тук.

**Как работи**

1. **Build**: прави план, чете проекта и пише кода.
2. **Verify**: пуска проверка, за да види дали работи.
3. **Fix**: ако има грешка, чете я и поправя кода.
4. **Result**: казва накратко какво е направил и какво е проверил.

**Ти държиш контрола**

- Командите чакат твоето разрешение, преди да се изпълнят.
- Всяка промяна се вижда в Diff. Приемаш я или я връщаш с един клик.
- Можеш да му пишеш, докато работи, или да го спреш по всяко време.

**Втори поглед**

- **„Критик“**: друг модел преглежда кода и снимки на страницата, на екрана и при печат.
- **Измерване**: Mini сам засича елементи, които излизат извън рамката си.
- **„Дай идеи“**: предложения какво да добавиш. Ти избираш кое си струва.

**Подробности**

- Приложение за Windows с интерфейс на български, направено с Tauri, Rust и React.
- Работи с [BgGPT](https://models.bggpt.ai/) и твой API ключ, който се пази в Windows Credential Manager.
- Файловете остават в твоята папка. Към BgGPT отива само това, което е нужно за задачата.

Моделите понякога грешат, затова преглеждай промените, преди да ги приемеш.

Mini е по-малкият събрат на [FORGENITY IDE](https://forgenity.com/bg).

---

© 2026 Forgenity | Dean Bouzekow
