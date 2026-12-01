# Bakım Notu — 2026-12-01 (sürüm 4.1 → 4.2)

## Ne değişti
- `yontem-kaynaklari.md`: "Doğrulanmadı" künyelerinden 15'i Crossref (api.crossref.org) ile tarandı; 14'ü doğrulandı (yazar, başlık, dergi, yıl eşleşti), 1'i bulunamadı. Künye metinleri değişmedi.
- `guncellik-kaydi.md`: sürüm 4.2, künye sayıları (29 doğrulandı, 2 bulunamadı, 26 doğrulanmadı), künye ve Python paketi satırlarının tarihi 2026-12-01.
- `SKILL.md` başlığı v4.2 ile eşitlendi (frontmatter dokunulmadı).
- `requirements.txt` değişmedi.

## Doğrulanan künyeler (Crossref, https://api.crossref.org/works, 2026-12-01)
| Anahtar | DOI | Not |
|---|---|---|
| friedman2008 | 10.1093/biostatistics/kxm045 | Crossref çevrimiçi yıl 2007; basılı 2008 (nota yazıldı) |
| hayes2015 | 10.1080/00273171.2014.962683 | |
| henseler2015 | 10.1007/s11747-014-0403-8 | Crossref çevrimiçi yıl 2014; basılı 2015 (nota yazıldı) |
| higgins2002 | 10.1002/sim.1186 | |
| hoenig2001 | 10.1198/000313001300339897 | |
| hu1999 | 10.1080/10705519909540118 | |
| intHout2014 | 10.1186/1471-2288-14-25 | |
| kim2013 | 10.5395/rde.2013.38.1.52 | |
| koenker1978 | 10.2307/1913643 | |
| koo2016 | 10.1016/j.jcm.2016.02.012 | |
| lakens2013 | 10.3389/fpsyg.2013.00863 | |
| lakens2017 | 10.1177/1948550617697177 | Toplu aramada preprint çıktı; DOI ile doğrudan sorgulanıp SPPS kaydı (2017) doğrulandı |
| liang1986 | 10.1093/biomet/73.1.13 | |
| little1988 | 10.1080/01621459.1988.10478722 | |

## Bulunamayan
- holm1979 (Scand J Stat 1979): Crossref'te eşleşen kayıt yok (yalnızca ilgisiz/1987 Biometrics düzeltmesi çıktı). `Bulunamadı` yazıldı, DOI yazılmadı; JSTOR/yayıncıdan elle doğrulanmalı.
- foygel2010 önceki bakımdan `Bulunamadı`.

Kalan "Doğrulanmadı": 26 künye (çoğu kitap; Crossref ile güvenilir doğrulanamaz, sonraki bakımda PubMed/yayıncı ile).

## Test
`python3 akademik-makale-asistani/scripts/duman_testi.py` → TÜMÜ GEÇTİ (7 modül).

## Belirsiz kalanlar / yapılmayanlar
- CONSORT, SPIRIT, PRISMA ve diğer raporlama yönergeleri, ICMJE, APA, atıf güncelliği normu, ileri yöntem standartları ve bağlayıcı kataloğu bu bakımda birincil kaynaktan yeniden kontrol edilmedi; tarihleri (2026-10-28) ve içerikleri değiştirilmedi.
- Paket sürümleri yükseltilmedi (yeni sürüm kontrolü yapılmadı; mevcutlarla testler geçiyor).
