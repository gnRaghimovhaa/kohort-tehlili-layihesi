# Kohort Təhlili

## Layihənin məqsədi

Bu layihədə istifadəçilərin tapşırıq tamamlama davranışı kohort analizi vasitəsilə araşdırılmışdır.

Yanvar və Fevral ayında başlayan iki sintetik kohort-un 4 həftəlik tapşırıq tamamlama faizləri müqayisə edilmişdir.

Məqsəd istifadəçilərin qoşulduqları dövrə əsasən davranış fərqlərini və tapşırıq tamamlama aktivliyini analiz etməkdir.

---

## Dataset haqqında

Analiz əvvəlki tapşırıqdan əldə edilmiş təmizlənmiş dataset əsasında aparılmışdır.

İstifadə olunan fayl:

`data/clean_task6.csv`

Dataset istifadəçilərin aktivlik və tapşırıq tamamlama məlumatlarını ehtiva edir.

Əsas istifadə olunan sütunlar:

- `user_id` — istifadəçinin unikal identifikatoru
- `accepted_date` — istifadəçinin başladığı tarix
- `completed_week` — tamamlanan həftə məlumatı

Ətraflı məlumat üçün `Data_Dictionary.md` faylına baxmaq olar.

---

## Kohort necə müəyyən edildi?

Kohort istifadəçinin ilk aktiv olduğu ay əsasında müəyyən edilmişdir.

Eyni ayda ilk dəfə aktiv olan istifadəçilər eyni kohort qrupuna daxil edilmişdir.

Məsələn:

- 2026-01 → Yanvar kohortu
- 2026-02 → Fevral kohortu

---

## İstifadə olunan alətlər

- Python
- Pandas
- Jupyter Notebook
- Matplotlib
- Seaborn

---

## Analiz mərhələləri

1. İstifadəçilərin ilk aktivlik ayına əsasən kohort qrupları yaradıldı.
2. Hər kohort üçün 1–4-cü həftələr üzrə tapşırıq tamamlayan istifadəçilərin sayı hesablandı.
3. Nəticələr faiz göstəricilərinə çevrildi.
4. Kohort nəticələri cədvəl, qrafik və heatmap vasitəsilə vizuallaşdırıldı.

---

## Nəticələr

Analiz nəticəsində:

- 2026-01 kohort-da ən yüksək tamamlanma göstəricisi 3-cü həftədə müşahidə edilmişdir (50%).
- 2026-02 kohort-da ən yüksək tamamlanma göstəricisi 4-cü həftədə müşahidə edilmişdir (75%).

Nəticələr aşağıdakı vizuallaşdırmalar vasitəsilə yoxlanılmışdır:

- `cohort-completed_week.png`
- `cohort-completed_week_percent.png`
- `heatmap.png`

---

## Səhv və boş hal yoxlamaları

Analizin düzgün işləməsini yoxlamaq üçün əlavə test halları hazırlanmışdır.

### Boş vəziyyət

Tamamlama məlumatı olmayan və ya boş dəyərə malik hallar yoxlanılmışdır.

Gözlənilən nəticə:

- Boş məlumatlar yanlış tamamlanma kimi hesablanmamalıdır.
- Belə hallar ayrıca müəyyən edilməlidir.

Screenshot:

`screenshots/practice_task_empty_situation.png`

---

### Səhv məlumat vəziyyəti

Uyğunsuz və səhv daxil edilmiş məlumatlarla analiz yoxlanılmışdır.

Gözlənilən nəticə:

- Səhv məlumatlar nəticəni pozmamalıdır.
- Sistem bu halları düzgün şəkildə müəyyən etməlidir.

Screenshot:

`screenshots/practice_task_wrong_situation.png`

---

## Layihə strukturu

```text
task-7/
│
├── data/
│   └── clean_task6.csv
│
├── reports/
│   └── summary.md
│
├── screenshots/
│   ├── cohort-completed_week.png
│   ├── cohort-completed_week_percent.png
│   ├── heatmap.png
│   ├── practice_task_empty_situation.png
│   └── practice_task_wrong_situation.png
│
├── cohort_analysis.ipynb
├── Data_Dictionary.md
└── README.md
```



---

## İşə salınma

1. Lazım olan kitabxanaları quraşdırın:

```bash
pip install pandas matplotlib seaborn