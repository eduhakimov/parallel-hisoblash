# parallel-hisoblash — QA jurnali

## Tekshiruv usullari (2026-11-28)
- Avtomatik brauzer sinovi (`sinov_brauzer.py`): har sahifa headless Chrome'da ochildi, har vidjet yechim bilan sinaldi (JS xatolar, test natijalari).
- DOM sinovi (390 px va 1280 px): konsol xatolari, buzuq rasm, target'siz tashqi havola, gorizontal toshish, © va profil havolasi.
- Statik sinov: h2 sarlavhalar fan dasturi rejasi bilan aynan mos, emoji yo‘q, Mustaqil ish bandi `kurs.py` dan aynan.
- `tekshir.py`: barcha Python/SQL yechimlari testlardan o‘tadi.
- Mazmun tekshiruvi: har bir dars to‘liq o‘qildi (fakt, test kalitlari, imlo) — agentlar topdi, men tasdiqlab tuzatdim.

## Umumiy tuzatishlar
- Mobil ekranda yuqori panel toshishi — dvigatelda tuzatildi (asos.css, dvigatel egasi).
- `data-sub="Lugʻat"` (U+02BB) → `Lug‘at` (U+2018) barcha darslarda.
- `<table>` lar `.table-wrap` ichiga olindi (telefonda gorizontal aylantirish).
- Checklist (`ul.checklist`) telefonda toshishi — dvigatel egasiga yuborildi.

## Tuzatilgan nuqsonlar
- m02, a04: RS tahlil — f = Σ|xᵢ₊₁−xᵢ| «silliqlik» emas, «notekislik» (Regular = f oshadi).
- a04 (Blind detection, 3-test): (0.5, 0.4) ikkala markazdan teng masofada edi → (0.55, 0.4).
- m07: replikatsiya — to‘xtash ehtimoli (1 − a) ga ko‘payadi (a karra emas).
- m06: buzilgan jumla (kalit hosil qiluvchi xesh); a03 noaniq ibora; a05 grammatika; a06 test nomi «chegara 90».
- Shiorlar: «… kelish» → «… kelishib ol» (a07, m07).
- O‘zgartirilmadi (fan dasturi): a02 «aqsimlangan».
## Brauzer: 24/24 sahifa JS xatosiz.
