# Kohort Təhlili Nəticələrinin Xülasəsi

## Kohort tərifi

Bu analizdə cohort istifadəçilərin qəbul olduqları ay əsasında müəyyən edilmişdir. Eyni ayda qəbul olunan istifadəçilər eyni kohort qrupuna daxil edilmişdir.

## Praktik nümunə nəticəsi

Yanvar və fevral ayında qəbul olunan iki sintetik kohort-un 4 həftəlik tamamlanma faizləri müqayisə edilmişdir.

Nəticələr:

- 2026-01 kohort:
  - 1-ci həftə: 25%
  - 2-ci həftə: 0%
  - 3-cü həftə: 50%
  - 4-cü həftə: 25%

- 2026-02 kohort:
  - 1-ci həftə: 0%
  - 2-ci həftə: 25%
  - 3-cü həftə: 0%
  - 4-cü həftə: 75%

Nəticələr kohort cədvəli və heatmap vizuallaşdırması ilə yoxlanılmışdır.

## Səhv və boş hal yoxlamaları

Mövcud kohort-lar üçün nəticələr uğurla göstərilmişdir. Mövcud olmayan tarixlər random yaradılaraq yoxlanılmış və belə hallarda sistem "kohort mövcud deyil" nəticəsi qaytarmışdır.

## Kiçik nümunənin təsiri

Bu analiz kiçik istifadəçi nümunəsi əsasında aparılmışdır. İstifadəçi sayı az olduqda bir neçə istifadəçinin davranışı ümumi faiz göstəricilərinə böyük təsir göstərə bilər.

Məsələn, bir kohort daxilində istifadəçi sayı az olduqda bir istifadəçinin tapşırığı tamamlaması və ya tamamlamaması nəticədə böyük faiz dəyişikliklərinə səbəb ola bilər.

Bu səbəbdən kiçik nümunələrdə əldə olunan nəticələr yalnız mövcud məlumat üçün keçərlidir və daha böyük məlumat dəsti ilə aparılan analiz daha stabil nəticələr verə bilər.

## Boş kohort və həftələr üzrə məhdudiyyətlər

Bəzi ;ohort-larda müəyyən həftələr üzrə aktiv istifadəçi sayı 0 ola bilər. Bu halda həmin həftənin tamamlanma göstəricisi 0% kimi göstərilmişdir.

0% nəticəsi həmin həftə ərzində müşahidə olunan tamamlanmanın olmadığını göstərir. Lakin bu, istifadəçilərin gələcək həftələrdə tamamlamayacağı anlamına gəlmir.

## İstifadə olunan alətlər

- Python
- Pandas
- Matplotlib
- Seaborn
- Visual Studio
- Jupyter Notebook

## Ümumi nəticə

Cohort analizi istifadəçilərin zaman üzrə tamamlanma davranışını müqayisə etmək üçün faydalı üsuldur. Lakin nəticələri qiymətləndirərkən nümunə ölçüsü, çatışmayan məlumatlar və boş kohort halları nəzərə alınmalıdır.
