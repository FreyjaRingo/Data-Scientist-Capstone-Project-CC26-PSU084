# Technical Report - NutriMatch Data Science

## Project Overview

NutriMatch adalah sistem rekomendasi makanan berbasis kebutuhan pengguna. Tim Data Science bertugas menyiapkan dataset makanan yang siap dipakai AI Engineer untuk training, ranking, dan filtering rekomendasi.

## Data Sources

Dataset utama berasal dari Indonesian food nutrition dataset yang kemudian digabungkan dengan dataset alergen, recipe reference, user profile schema, serta dataset tambahan untuk konteks menu, ingredient, dan meal time.

Dataset mentah tidak dipush ke repository agar ukuran repository tetap ringan. Link dan fungsi dataset dicatat di `orang_b/dataset_sources/raw_dataset_links.md`.

## Data Cleaning

Tahap cleaning mencakup:

- Standardisasi `food_name` dan `food_name_clean`.
- Validasi kalori dan makro.
- Penghapusan bahan mentah/bumbu dari dataset utama rekomendasi.
- Sinkronisasi dataset final dengan update teammate `train_ready_dataset_v6.csv`.
- Audit dan penggantian image URL yang kosong/rusak.

## Feature Engineering

Fitur yang ditambahkan:

- Kategori makanan (`food_category`, `recommendation_item_type`).
- Bahan dasar (`base_ingredient`, `base_ingredient_tags`).
- Meal time (`primary_meal_time`, `suitable_breakfast`, `suitable_lunch`, `suitable_dinner`).
- Halal guardrail (`halal_status`, `is_halal_candidate`).
- Meal pairing (`pairing_group`, `pairing_role`, `meal_template_role`, `meal_combo_valid`).
- Image quality (`image_url_status`, `image_url_source`).

## Final Dataset

Final dataset:

- File: `orang_b/final_datasets/train_ready_dataset.csv`
- Rows: 591
- Columns: 78
- Image URL invalid: 0
- Pairing groups: 11
- Halal candidate rows: 583

## Dashboard

Dashboard interaktif dibuat di:

`orang_b/dashboard/nutrimatch_data_science_dashboard.html`

Dashboard menyediakan:

- KPI row, kolom, halal candidate, image refreshed, meal combo valid.
- Chart pairing group, meal template role, halal status, primary meal time.
- Food explorer dengan filter dan search.

## Deployment

Dataset siap pakai disinkronkan ke:

- `orang_b/final_datasets/` untuk repo Data Science.
- `data/ready/` untuk repo gabungan NutriMatch.

## A/B Testing

Rencana A/B testing membandingkan baseline nutrisi melawan rekomendasi feature-rich yang memakai kategori makanan, meal time, halal guardrail, dan pairing. Detail ada di `orang_b/docs/ab_testing_plan.md`.

## Risk and Limitation

- `halal_candidate` adalah guardrail rule-based, bukan sertifikasi halal resmi.
- Beberapa image URL rusak diganti dengan fallback kategori, bukan foto spesifik makanan.
- Label alergen unknown tetap harus diperlakukan konservatif untuk user alergi kritis.

## Conclusion

Dataset final sudah siap digunakan oleh AI Engineer untuk rekomendasi yang lebih variatif, aman secara alergi/halal, memiliki pairing makanan, dan memiliki image URL yang dapat dipakai frontend.
