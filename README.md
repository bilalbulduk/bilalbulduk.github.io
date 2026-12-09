# bilalbulduk.com

Bilal Bulduk'un kişisel akademik web sitesi. [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) şablonu ile
yapıldı, GitHub Pages'te yayınlanıyor.

## Nasıl çalışıyor

1. `main` dalına yapılan her değişiklikten sonra **Actions → Deploy site** iş akışı siteyi derliyor.
2. Derlenmiş site `gh-pages` dalına yazılıyor. GitHub Pages bu dalı `bilalbulduk.com` adresinde yayınlıyor.
3. Derleme 3–5 dakika sürüyor. Kırmızı çarpı çıkarsa Actions'taki hata mesajına bak.

## Önemli dosyalar

| Dosya | Ne işe yarar |
| --- | --- |
| `_config.yml` | Ad, alan adı (`url`), SEO açıklaması, anahtar kelimeler, özellik ayarları |
| `_data/socials.yml` | Profil bağlantıları (ORCID, INSPIRE, Scholar, Scopus, GitHub, arXiv) |
| `_config.yml` → `contact_email`, `contact_email_gtu` | E-posta adresleri (İTÜ ve GTÜ). Ana sayfada bot korumalı gösterilir; `socials.yml`'ye **ekleme**, oraya yazılırsa düz metin olarak yayınlanır |
| `_bibliography/papers.bib` | **Tüm yayınlar.** Yayınlar sayfası buradan üretiliyor |
| `_pages/about.md` | Ana sayfa: biyografi ve araştırma ilgi alanları |
| `_pages/research.md` | Araştırma sayfası |
| `_pages/publications.md` | Yayınlar sayfasının düzeni (makale / bildiri / tez grupları) |
| `_pages/talks.md` | Konuşmalar tablosu |
| `_pages/teaching.md` | Öğretim ve mentorluk |
| `_pages/cv.md` | CV sayfası |
| `assets/css/main.scss` | **Sitenin tasarımı.** Üst kısım şablonun dosyası, altındaki "Site design layer" bölümü bize ait: renkler (`--bb-…`), yazı tipleri, numaralı listeler, ikonlar |
| `assets/img/prof_pic.jpg` | Profil fotoğrafı (4:5 dikey) |
| `assets/img/teaching/` | Teaching sayfasındaki ders fotoğrafı |
| `assets/img/logos/itu.png`, `gtu.png` | (İsteğe bağlı) E-posta satırlarındaki üniversite logoları. Dosya yoksa genel bir üniversite ikonu görünür |
| `assets/pdf/` | CV ve slaytlar |
| `CNAME` | Alan adı (`bilalbulduk.com`). Silme |

## Yeni makale eklemek

1. INSPIRE'da makalenin sayfasında **cite → BibTeX** ile girdiyi kopyala.
2. `_bibliography/papers.bib` dosyasında doğru bölüme yapıştır.
3. Şu alanları ekle:
   - `abbr = {PRD},`: soldaki kısa etiket (PRD, JCAP, PLB, arXiv…)
   - `arxiv = {2601.01234},`: arXiv butonu
   - `inspirehep_id = {1234567},`: INSPIRE atıf rozeti. Bu sayı, makalenin INSPIRE adresindeki numara: `inspirehep.net/literature/1234567`
   - `bibtex_show = {true},`: "Bib" butonu
   - Ana sayfada görünsün istersen `selected = {true},`. Ana sayfada en fazla 3 tane olsun, eskisinden kaldır.
4. Konferans bildirisiyse girdi türünü `@inproceedings` yap. Tezler `@mastersthesis` ya da `@phdthesis` olur.
5. arXiv'deki bir makale dergide çıkınca aynı girdiye `journal`, `volume`, `pages`, `doi` alanlarını ekle ve `abbr`'ı değiştir.
6. Commit et. Birkaç dakika içinde site güncellenir.

## Konuşma eklemek

`_pages/talks.md` tablosunun **en üstüne** bir satır ekle. Slayt varsa `assets/pdf/talks/` klasörüne koyup bağlantı ver.

## Fotoğraf ve CV

- **Fotoğraf:** `assets/img/prof_pic.jpg` (yaklaşık 4:5 dikey kadraj). Değiştirince tarayıcı eskisini önbellekten gösterebilir; Ctrl+Shift+R ile yenile.
- **CV:** PDF'i `assets/pdf/cv.pdf` olarak ekle. Sonra:
  - `_pages/cv.md` içindeki indirme butonunun yorum işaretlerini kaldır (`<!--` ve `-->`).
  - `_data/socials.yml` içindeki `cv_pdf` satırının başındaki `#` işaretini sil.

## Araştırma şekilleri

`_pages/research.md` içinde her başlığın altında, `{% comment %}` … `{% endcomment %}` arasında hazır bir şekil bloğu var.
Şekli `assets/img/research/` klasörüne bloktaki dosya adıyla koy, sonra `{% comment %}` ve `{% endcomment %}` satırlarını sil.

## Yerelde önizleme (isteğe bağlı)

Docker kuruluysa depo klasöründe:

```bash
docker compose up
```

Sonra tarayıcıda <http://localhost:8080> adresini aç. Değişiklikler kaydettikçe yenilenir. Durdurmak için `Ctrl+C`.

Docker yoksa önizlemeye gerek yok: değişikliği GitHub'da yap, Actions bitince siteye bak.

## Alan adı ve DNS (Cloudflare)

Bunlar bir kere yapıldı, normalde dokunmaya gerek yok:

| Tür | Ad | Değer | Proxy |
| --- | --- | --- | --- |
| A | `@` | 185.199.108.153 | DNS only |
| A | `@` | 185.199.109.153 | DNS only |
| A | `@` | 185.199.110.153 | DNS only |
| A | `@` | 185.199.111.153 | DNS only |
| CNAME | `www` | `bilalbulduk.github.io` | DNS only |
| TXT | `_github-pages-challenge-bilalbulduk` | GitHub'ın verdiği doğrulama kodu | — |

GitHub ayarları: **Settings → Pages → Source:** `Deploy from a branch`, `gh-pages` / `(root)`. **Custom domain:**
`bilalbulduk.com`. **Enforce HTTPS** işaretli olmalı.

## Bakım notu

- Renkleri değiştirmek için `assets/css/main.scss` içindeki `--bb-accent` (vurgu rengi), `--bb-paper` (zemin) ve `--bb-ink` (metin) değerlerine bak. Açık ve koyu mod için ayrı ayrı tanımlı.

- INSPIRE atıf sayıları derleme sırasında alınıyor. Sayılar sadece site yeniden derlendiğinde (her commit'te) güncelleniyor. İstersen Actions → Deploy site → **Run workflow** ile elle de derletebilirsin.

- Bu site al-folio 1.x üzerine kurulu. Derleme `.github/workflows/deploy.yml` ile yapılıyor (Ruby `3.3`).
- Şablonun demo iş akışları (Lighthouse, CV render, testler vb.) gereksiz hata e-postası üretmesin diye silindi.
- Orijinal şablon belgeleri `docs/` klasöründe.
