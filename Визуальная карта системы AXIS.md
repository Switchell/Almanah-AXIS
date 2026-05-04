# Визуальная карта системы AXIS

**Дата:** 2026-05-02  
**Формат:** Mermaid-диаграммы для Obsidian / GitHub  

---

## 1. Общая архитектура AXIS

```mermaid
graph TB
    %% Стили
    classDef core fill:#1a1a2e,color:#fff,stroke:#e94560,stroke-width:3
    classDef protocol fill:#16213e,color:#fff,stroke:#0f3460,stroke-width:2
    classDef blocks fill:#0f3460,color:#ddd,stroke:#533483,stroke-width:2
    classDef meta fill:#533483,color:#ddd,stroke:#e94560,stroke-width:2
    classDef bridges fill:#2d4059,color:#ddd,stroke:#e94560,stroke-width:1
    
    subgraph AXIS["СИСТЕМА AXIS — полная архитектура"]
        direction TB
        
        %% ЯДРО
        CORE["⚫ ЯДРО AXIS"]:::core
        
        CORE0["0 — Пустота / Потенциал"]:::core
        CORE1["1 — Импульс / Действие"]:::core
        CORESNR["SNR = Signal / Resistance"]:::core
        COREPHI["Φ — Золотой резонанс"]:::core
        
        CORE --> CORE0
        CORE --> CORE1
        CORE --> CORESNR
        CORE --> COREPHI
        
        %% КОНТУРЫ
        subgraph CONTOURS["7 КОНТУРОВ"]
            C0["Контур 0: Ядро Нулевой Точки"]:::protocol
            C1["Контур 1: Динамика Фрактала"]:::protocol
            C2["Контур 2: Биологическая Оболочка"]:::protocol
            C3["Контур 3: Информационные Поля"]:::protocol
            C4["Контур 4: Энергообмен"]:::protocol
            C5["Контур 5: Пространство Вариантов"]:::protocol
            C6["Контур 6: Социальный Интерфейс"]:::protocol
            C7["Контур 7: Архивация и Выход"]:::protocol
        end
        
        CORE0 --- C0
        C0 --> C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
        
        %% 64 ЯЧЕЙКИ
        subgraph NAV["64 ЯЧЕЙКИ = 8 блоков × 8"]
            B1["Блок 1: Субъект и Творчество"]:::blocks
            B2["Блок 2: Железо Материи"]:::blocks
            B3["Блок 3: Психогенетика"]:::blocks
            B4["Блок 4: ..."]:::blocks
            B5["Блок 5: Социум и Матрица"]:::blocks
            B6["Блок 6: ..."]:::blocks
            B7["Блок 7: Высокие Технологии и ИИ"]:::blocks
            B8["Блок 8: Космос и Герметизм"]:::blocks
        end
        
        CORE --- NAV
        
        %% НАВИГАТОР (мета-уровень)
        subgraph META["МЕТА-УРОВЕНЬ НАВИГАТОРА"]
            CELL65["65-я ячейка — Наблюдатель за Наблюдателем"]:::meta
            LUFT["Люфт — зазор для свободы"]:::meta
            NAT["Натяжение — творческое напряжение"]:::meta
        end
        
        NAV --- META
        
        %% III РАЗДЕЛ
        subgraph SELFCHECK["III РАЗДЕЛ — Самопроверка"]
            ANTI["Анти-оверлок: что AXIS НЕ продаёт"]:::meta
            SHADOW["Тень Оператора — предупреждение элитизма"]:::meta
            CONTRACT["Контракт чтения"]:::meta
            LOVE["Любовь без депрошивки другого"]:::meta
            NATURE["Лес и вода как со-узлы, не декор"]:::meta
        end
        
        META --- SELFCHECK
    end
```

---

## 2. Анатомия 64 ячеек (детально)

```mermaid
graph LR
    classDef block fill:#0f3460,color:#fff,stroke:#533483,stroke-width:2
    classDef cell fill:#16213e,color:#ccc,stroke:#0f3460,stroke-width:1
    classDef meta fill:#533483,color:#ddd,stroke:#e94560,stroke-width:2

    subgraph BLOCKS["8 блоков × 8 ячеек = 64"]
        direction TB
        
        B1["Блок 1<br/>Субъект и Творчество<br/>Ячейки 1-8"]:::block
        B2["Блок 2<br/>Железо Материи<br/>Ячейки 9-16<br/>Атом → Клетка → Нерв"]:::block
        B3["Блок 3<br/>Психогенетика<br/>Ячейки 17-24<br/>Род → Сценарий → Точка Сброса"]:::block
        B4["Блок 4<br/>Эмоции и Тело<br/>Ячейки 25-32"]:::block
        B5["Блок 5<br/>Социум и Матрица<br/>Ячейки 33-40<br/>Эгрегор → Толпа → Свобода"]:::block
        B6["Блок 6<br/>Коммуникация<br/>Ячейки 41-48"]:::block
        B7["Блок 7<br/>Высокие Технологии и ИИ<br/>Ячейки 49-56<br/>Алгоритм → Нейросеть → Сингулярность"]:::block
        B8["Блок 8<br/>Космос и Герметизм<br/>Ячейки 57-64<br/>Ритм → Полярность → Завершение"]:::block
        
        B1 --- B2 --- B3 --- B4 --- B5 --- B6 --- B7 --- B8
    end
    
    CELL65["65-я ячейка<br/>Наблюдатель"]:::meta
    BLOCKS --- CELL65
```

---

## 3. Научные мосты AXIS

```mermaid
graph TB
    classDef axis fill:#1a1a2e,color:#fff,stroke:#e94560,stroke-width:3
    classDef bridgeStrong fill:#00b894,color:#fff,stroke:#00b894,stroke-width:1
    classDef bridgeMedium fill:#fdcb6e,color:#333,stroke:#fdcb6e,stroke-width:1
    classDef bridgeSpec fill:#e17055,color:#fff,stroke:#e17055,stroke-width:1

    AXIS["AXIS"]:::axis
    
    subgraph STRONG["✅ Сильные мосты (признано наукой)"]
        HRV["HRV-когерентность<br/>(HeartMath, Lehrer, McCraty)"]:::bridgeStrong
        NEUROPLAST["Нейропластичность<br/>(Hölzel, Lazar)"]:::bridgeStrong
        PNI["Психонейроиммунология<br/>(Buric, Kiecolt-Glaser)"]:::bridgeStrong
        PLACEBO["Плацебо / Ноцебо<br/>(Kaptchuk, Stein)"]:::bridgeStrong
        VAGUS["Вагус / ось мозг-сердце<br/>(Valenza, Porges)"]:::bridgeStrong
        SR["Стохастический резонанс<br/>(McDonnell, Herrmann)"]:::bridgeStrong
        QBIOL["Квантовая биология<br/>(Yukawa, 2025)"]:::bridgeStrong
        CIRCAD["12-часовые ультрадианные ритмы<br/>(Chen, 2025)"]:::bridgeStrong
        BIOMAG["Биоэлектромагнетизм<br/>(Wang, 2025)"]:::bridgeStrong
        EPIGEN["Эпигенетика"]:::bridgeStrong
        FREEEN["Free Energy Principle<br/>(Friston)"]:::bridgeStrong
        SOMATIC["Соматические маркеры<br/>(Damásio)"]:::bridgeStrong
    end
    
    subgraph MEDIUM["🟡 Средние (спорно / развивается)"]
        IIT["IIT — интегрированная информация<br/>(Tonini, Cogitate 2025)"]:::bridgeMedium
        NEUROEST["Нейроэстетика — Φ в мозге<br/>(Zeki, Ramachandran)"]:::bridgeMedium
        QTHERMO["Квантовая термодинамика<br/>(Lloyd, England)"]:::bridgeMedium
        CHAOS["Теория хаоса / самоорганизация<br/>(Prigogine)"]:::bridgeMedium
        PSYCHED["Психоделики / DMN-обнуление<br/>(Carhart-Harris)"]:::bridgeMedium
        POLYVAG["Поливагальная теория<br/>(Porges) — спорна"]:::bridgeMedium
    end
    
    subgraph SPEC["⚠️ Спекулятивные (гипотеза)"]
        ORCHOR["Orch-OR / микротрубочки<br/>(Penrose-Hameroff)"]:::bridgeSpec
        GCP["Global Consciousness Project"]:::bridgeSpec
        BIOPHOT["Биофотоны / коммуникация светом<br/>(Popp)"]:::bridgeSpec
    end
    
    AXIS --> STRONG
    AXIS --> MEDIUM
    AXIS --> SPEC
```

---

## 4. Дорожная карта: от метафоры к протоколу

```mermaid
gantt
    title AXIS: Roadmap от метафоры к верифицированному протоколу
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    
    section Фаза 1 — База
    Собрать N=30 для пилота        :done, 2026-05-01, 2026-06-01
    Pre-оценка (HRV + анкеты)       :done, 2026-05-15, 2026-06-01
    8-недельный протокол            :active, 2026-06-01, 2026-08-01
    
    section Фаза 2 — Анализ
    Post-оценка                      :2026-08-01, 2026-08-15
    Статистический анализ            :2026-08-15, 2026-09-01
    Публикация протокола             :2026-09-01, 2026-10-01
    
    section Фаза 3 — Расширение
    EEG-верификация (N=10)          :2026-10-01, 2026-12-01
    Сравнение с MBSR (РКИ N=60)     :2026-12-01, 2027-04-01
    Биофотоны / PNI (N=20)          :2027-04-01, 2027-08-01
    
    section Фаза 4 — Продукт
    AXIS app / guided protocol      :2027-01-01, 2027-06-01
    Открытая база данных            :2027-06-01, 2027-09-01
```

---

## 5. Связь AXIS с внешними системами

```mermaid
graph TB
    classDef axis fill:#e94560,color:#fff,stroke:#e94560,stroke-width:2
    classDef external fill:#2d4059,color:#ddd,stroke:#0f3460,stroke-width:1
    classDef overlap fill:#533483,color:#ddd,stroke:#e94560,stroke-width:1

    AXIS["AXIS"]:::axis
    
    subgraph OVERLAP["Пересечения с существующими системами"]
        ICHING["И-Цзин — 64 гексаграммы<br/>Параллель: структура 64"]:::overlap
        DNA["Генетический код — 64 кодона<br/>Параллель: численное совпадение"]:::overlap
        HUMAN["Human Design — 64 ворота<br/>Параллель: комбинаторика"]:::overlap
        IIT["IIT — интегрированная информация<br/>Параллель: Φ = мера интеграции"]:::overlap
        POLY["Поливагальная теория<br/>Параллель: 0 = вентральный вагус"]:::overlap
        DMN[" Default Mode Network<br/>Параллель: 1 = DMN, 0 = подавление DMN"]:::overlap
        FLOW["Состояние потока (Csikszentmihalyi)<br/>Параллель: 0→1 = поток"]:::overlap
        ENNE["Enneagram — 9 типов<br/>Параллель: 9 = 3², другой уровень"]:::overlap
        MBTI["MBTI — 16 типов<br/>Параллель: 16 = 2⁴, не 64"]:::overlap
    end
    
    AXIS --> OVERLAP
```

---

## 6. Уравнения и ключевые формулы

```mermaid
graph LR
    classDef formula fill:#1a1a2e,color:#fff,stroke:#e94560,stroke-width:2
    classDef note fill:#16213e,color:#ccc,stroke:#0f3460,stroke-width:1

    F1["X = Σ(Signal/Resistance) ↑ Φ<br/>Уравнение Сингулярности"]:::formula
    N1["SNR = P_signal / P_noise<br/>Отношение сигнал/шум (Shannon)"]:::formula
    N2["0 = минимальная энтропия<br/>1 = чистый импульс из тишины"]:::formula
    N3["64 = 2⁶ = 6 бит информации<br/>= 64 кодона ДНК<br/>= 64 гексаграммы И-Цзин"]:::formula
    N4["12 = 3 × 4 = 12 пар нервов<br/>= 12 шагов цикла<br/>= 12 часовых циклов"]:::formula
    N5["Φ ≈ 1.618 = золотое сечение<br/>= предел F(n+1)/F(n)"]:::formula
    N6["3-6-8-12 = архитектура<br/>3: Триада (0/1/Наблюдатель)<br/>6: Битность<br/>8: Октет стабильности<br/>12: Фазовость"]:::formula
    
    F1 --- N1
    F1 --- N2
    F1 --- N3
    F1 --- N4
    F1 --- N5
    F1 --- N6
```

---

## 7. Сводная карта: что обосновано, а что нет

```mermaid
pie title AXIS — статус научной обоснованности
    "✅ Признано (сильные мосты)" : 40
    "🟡 Средние / спорные" : 30
    "⚠️ Гипотезы / спекуляции" : 20
    "❌ За гранью науки (метафизика)" : 10
```

---

## 8. Практический протокол: поток состояний

```mermaid
stateDiagram-v2
    [*] --> ШУМ: автоматический режим
    ШУМ --> ДЕТЕКЦИЯ: осознанное внимание
    ДЕТЕКЦИЯ --> ЯКОРЬ: body scan / дыхание
    ЯКОРЬ --> 0_СОСТОЯНИЕ: когерентность > 0.7
    
    state 0_СОСТОЯНИЕ {
        [*] --> ТИШИНА
        ТИШИНА --> ИМПУЛЬС: возникает намерение
        ИМПУЛЬС --> ДЕЙСТВИЕ: выход из 0
        ДЕЙСТВИЕ --> ТИШИНА: импульс иссяк
    end
    
    0_СОСТОЯНИЕ --> ШУМ: потеря осознанности
    0_СОСТОЯНИЕ --> ИНТЕГРАЦИЯ: навык закреплён
    
    ИНТЕГРАЦИЯ --> [*]: 0/1 как базовый режим
    
    note right of 0_СОСТОЯНИЕ
        HRV Coherence > 0.7
        EEG: ↑ theta/alpha frontal
        Субъективно: тишина в голове
    end note
```

---

> **Все диаграммы — Mermaid-формат.**  
> Для просмотра в Obsidian: установить Community Plugin "Mermaid".  
> Для просмотра в браузере: вставить в любой Mermaid Live Editor (https://mermaid.live).
