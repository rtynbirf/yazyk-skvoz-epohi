<!--ФОРЖ:МУЗА:НАЧАЛО-->
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/yazyk-skvoz-epohi@main/repo-muse.svg" width="100%" alt="Муза yazyk-skvoz-epohi: мастерская КОЛОННА ПИСЬМЕН, кузня ПОЛИМАТ, раунд 12 · REVE=РЕВО" />
  <br/>
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/yazyk-skvoz-epohi@main/forge-divider.svg" width="62%" alt="делитель мастерской КОЛОННА ПИСЬМЕН" />
</div>
<!--ФОРЖ:МУЗА:КОНЕЦ-->

<!--ФОРЖ:ПАСПОРТ:НАЧАЛО-->
<div align="center">
  <img src="revo-page.svg" width="100%" alt="РЕВО-паспорт страницы yazyk-skvoz-epohi №62 в каноне ORNAMENTAL MYTHO-REALISM: орнаментальная решётка, медальон-миф, строение файлов, лексикон — по фактическому контенту" />
</div>

| ФАЙЛОВ | ПАПОК | КОММИТОВ | ОБНОВЛЕНО | РЕЛИЗОВ |
|---:|---:|---:|---|---:|
| 59 | 10 | 96 | 2026-11-30 | 1 |
<!--ФОРЖ:ПАСПОРТ:КОНЕЦ-->

# yazyk-skvoz-epohi

<div align="center">

<a href="https://github.com/rtynbirf/yazyk-skvoz-epohi"><img src="banner.png" width="100%" alt="yazyk-skvoz-epohi — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# yazyk-skvoz-epohi

<div align="center">

<a href="https://github.com/rtynbirf/yazyk-skvoz-epohi"><img src="banner.png" width="100%" alt="yazyk-skvoz-epohi — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# Язык сквозь эпохи · Дом-Автомат v21

<p align="center"><img src="https://cdn.jsdelivr.net/gh/rtynbirf/yazyk-skvoz-epohi@main/.github/social-preview.png" alt="yazyk-skvoz-epohi" width="100%"></p>

<div align="center">
  <img src="banner.png" width="100%" alt="Штандарт yazyk-skvoz-epohi: обсидиан и расплавленное золото, кузня rtynbirf" />
</div>








[![Страж дома](https://github.com/rtynbirf/yazyk-skvoz-epohi/actions/workflows/guard.yml/badge.svg)](https://github.com/rtynbirf/yazyk-skvoz-epohi/actions/workflows/guard.yml)
[![Счётчик-автомат](https://github.com/rtynbirf/yazyk-skvoz-epohi/actions/workflows/traffic.yml/badge.svg)](https://github.com/rtynbirf/yazyk-skvoz-epohi/actions/workflows/traffic.yml)

Семиэпохальное историко-лингвистическое эссе, построенное как **детерминированный конечный автомат**.

**Читать:** https://rtynbirf.github.io/yazyk-skvoz-epohi/

## Идея

Документ `M = (Q, Σ, δ, q₀, F)`:

- **Q** — десять состояний: обложка, семь эпох (Античность → XXI век), послесловие, автомат;
- **Σ** — символы: `scroll, next, prev, top, end, globe, shadow` (ваши действия);
- **δ** — таблица переходов (показана в состоянии q₉);
- **q₀** — обложка; **F = {q₉}** — акцептирующее состояние.

Прочитаете все семь эпох — машина объявит: **ω ∈ L(M), язык принят**.

Историческая ирония: классификацию конечных автоматов дал Хомский — герой эпохи VI. Регулярные языки (тип-3 его иерархии) — это в точности языки конечных автоматов. Дом, рассказывающий историю языка, сам является формальным языком.

## Что внутри

- **7 эпох × 7 кириллических шрифтов** — каждый стилистически соответствует эпохе: Cormorant (Античность), Vollkorn (Средневековье), EB Garamond (Новое время), Old Standard TT (Просвещение), Playfair Display (XIX век), PT Serif (XX век), Inter (XXI век).
- **3 слоя истории** — Канон / +Глобус (неевропейские параллели: Панини, Сюй Шэнь, Хильдегарда Бингенская, Ибн Рушд, Уильям Джонс, Мотоори Норинага, Бодуэн де Куртенэ, Выготский, Рош, Таннен) / +Тень (язык и власть: софисты и рабство, латынь и инквизиция, сожжение Доле, Эмский указ, ALPAC, авторские права эпохи LLM).
- **Живая машина** — лента переходов δ(qᵢ, a) → qⱼ в углу, δ-таблица и SVG-диаграмма состояний.
- **WCAG 2.2 AA** — контраст всех пар ≥ 5.4:1, фокус 2px/≥3:1, `prefers-reduced-motion`, полная работа без JavaScript.

## Карта клавиш

| Клавиша | Действие |
|---|---|
| `→` / `←` | следующее / предыдущее состояние |
| `1–7` | эпохи · `0` обложка · `8` послесловие · `9` автомат |
| `G` / `T` | добавить / убрать слой истории |
| `Home` / `End` | q₀ / q₉ |

## Ленты переходов

Лента — не метафора: в документе она и есть «лента переходов δ». Подписка — чтение той же машины со стороны.

- [δ-лента по-русски (RSS 2.0)](https://rtynbirf.github.io/yazyk-skvoz-epohi/feed.xml) — десять состояний q₀…q₉;
- [δ-лента latine (RSS 2.0)](https://rtynbirf.github.io/yazyk-skvoz-epohi/feed-la.xml) — вторая версия, *Lingua per Aetates*.

Обе ленты ссылаются друг на друга (`atom:link rel=alternate hreflang`), а документ объявляет их в `<head>`.

## Автоматика дома

Дом не просто изображает автомат — он им обслуживается. Ни одного внешнего сервиса:

- **Страж дома** (`.github/workflows/guard.yml`) — приёмка каждого изменения: Nu HTML Checker (vnu), XML-ленты, инварианты артефактов. Сам страж — ДКА из `scripts/check.py`: десять состояний, символы — артефакты дома, вердикт fail-closed: `ω ∈ L(G)`.
- **Счётчик-автомат** (`.github/workflows/traffic.yml`) — ежедневно в 03:37 UTC спрашивает GitHub traffic API и дописывает историю по дням в `traffic.json`; сумма истории показывается в подвале документа («визитов за всё время наблюдения»). Без cookies, без скриптов третьих сторон, ничего не хранит о читателе — считает только сам GitHub.
- **404** — единственное недетерминированное место дома: страница `δ(q, a) → ∅` с возвратом в q₀.

---
## Происхождение

Синтез материалов проекта: DOCX-эссе «Эпохи языка», HTML-версий v18–v19 (Linguistic Code), критического аудита и плана эпох — с учётом всех фактических правок аудита (Кратил и Гермоген вместо «герменевтов», четырёхзвенная цепь Аристотеля, Бопп «заложил основы»).

Ноль зависимостей. Один файл. Работает офлайн.

---
*2026 · сделано с уважением к читателю*

## Эпохальная типографика · раздел `epohi-typografika/`

Альтернативная сборка того же эссе — **«семь эпох · семь почерков»**: каждая эпоха набрана шрифтами, родственными письменности своего времени (Forum — римская капитель; Ruslan Display + Alegreya — вязь и рукописное перо; Oranienbaum + EB Garamond — первопечатники; Prata + Old Standard TT — классицизм; Oswald + Bitter — индустриальный век; Poiret One + Jost — ар-деко и модернизм; Unbounded + Inter + JetBrains Mono — настоящее). Все 14 семейств проверены на кириллические подмножества через Google Fonts API. Рельса навигации — типографская лента эпох; интерфейс дома вневременной. Генератор — `scripts/generate_epohi_html.py`.

**Читать:** https://rtynbirf.github.io/yazyk-skvoz-epohi/epohi-typografika/

<!--ФОРЖ:ПОДВАЛ-->
---

<div align="center">
  <sub>◆ картина и штандарт — ручная ковка <a href="https://github.com/rtynbirf">КУЗНИ ПОЛИМАТ</a> · ЧЕЛОВЕК=АККАУНТ=PID1 ◆</sub>
</div>
