# Məlumat Lüğəti (Data Dictionary) - Kohort Təhlili

| Sütun adı | Məlumat tipi | İzah |
|---|---|---|
| application_id | Integer | Hər müraciət üçün unikal identifikasiya nömrəsi |
| created_at | Date | İstifadəçinin müraciət və ya aktivlik tarixi |
| status | String | Müraciətin vəziyyəti (ACCEPTED, PENDING, REJECTED) |
| score | Integer | İstifadəçinin topladığı bal göstəricisi |
| program | String | İstifadəçinin müraciət etdiyi proqram istiqaməti |
| age | Integer | İstifadəçinin yaşı |
| cohort | String | İstifadəçinin ilk aktiv olduğu ay əsasında yaradılmış qrup |
| completed_week | Integer | Tapşırığın tamamlandığı həftə nömrəsi (1-4) |

## Dataset haqqında

- Dataset 100 sintetik müraciət məlumatından ibarətdir.
- Cohort analizi istifadəçilərin zaman üzrə tapşırıq tamamlama davranışlarını müqayisə etmək üçün tətbiq edilmişdir.
- `created_at` sütunundakı tarix məlumatlarından istifadə edərək cohort qrupları yaradılmışdır.

## Məlumat keyfiyyəti qeydləri

- Bəzi `created_at` tarixləri boşdur və bu məlumat çatışmazlığı kimi nəzərə alınmışdır.
- Analiz zamanı boş və səhv hallar üçün yoxlamalar aparılmışdır.
- Bütün nəticələr sintetik məlumat əsasında hazırlanmışdır.