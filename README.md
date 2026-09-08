# VITS — Variational Inference with adversarial learning for end-to-end Text-to-Speech

Семинарски рад из предмета **Вештачка интелигенција у говорним и аудио сигналима**.

## Опис

Пројекат демонстрира синтезу говора помоћу претренираног VITS модела (`facebook/mms-tts-eng`) са HuggingFace платформе. Укључује:

- Генерисање говорних узорака за пет тест реченица
- Визуализацију мел-спектрограма
- Мерење објективних метрика: RTF (Real-Time Factor) и UTMOS
- Оригинални допринос: анализа утицаја параметра `speaking_rate` на квалитет и брзину синтезе

## Структура пројекта

```
.
├── Untitled.ipynb             # Главна Jupyter свеска са експериментима
├── VITS.docx                  # Семинарски рад (Word документ)
├── VITS_Prezentacija.pptx     # Презентација
├── speaking_rate_analiza.png  # Визуализација анализе speaking_rate
├── vits_S1.wav ... vits_S5.wav        # Генерисани говорни узорци
├── vits_S1_mel.png ... vits_S5_mel.png  # Мел-спектрограми
├── vits_ls_0_7.wav            # Узорак са speaking_rate=0.7
├── vits_ls_1_0.wav            # Узорак са speaking_rate=1.0
├── vits_ls_1_3.wav            # Узорак са speaking_rate=1.3
├── requirements.txt           # Python зависности
└── venv/                      # Виртуелно окружење
```

## Инсталација

### 1. Клонирање репозиторијума

```bash
git clone <url>
cd obradaZvukaJelena
```

### 2. Креирање виртуелног окружења

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# или
venv\Scripts\activate     # Windows
```

### 3. Инсталација зависности

```bash
pip install -r requirements.txt
```

### 4. Покретање

Отворити `Untitled.ipynb` у Jupyter-у и покренути ћелије редом:

```bash
jupyter notebook Untitled.ipynb
```

## Резултати

### Евалуација по реченицама (speaking_rate=1.0)

| Реченица | Трајање (s) | RTF    | UTMOS |
|----------|-------------|--------|-------|
| S1       | 10.38       | 0.0814 | 4.223 |
| S2       | 5.38        | 0.1000 | 4.039 |
| S3       | 4.35        | 0.0982 | 4.181 |
| S4       | 3.01        | 0.1409 | 4.249 |
| S5       | 3.86        | 0.1091 | 3.676 |
| **Просек** |           | **0.1059** | **4.074** |

### Анализа утицаја параметра speaking_rate

| speaking_rate | Трајање (s) | RTF    | UTMOS |
|---------------|-------------|--------|-------|
| 0.7 (убрзан)  | 6.09        | 0.0998 | 4.037 |
| 1.0 (default) | 4.65        | 0.1251 | 4.217 |
| 1.3 (успорен) | 4.00        | 0.1248 | 4.101 |

Модел `facebook/mms-tts-eng` постиже RTF далеко испод 1.0, што значи да синтетише говор знатно брже од реалног времена.

## Захтеви

- Python 3.14+
- Интернет конекција за преузимање модела са HuggingFace (приближно 150MB)
