# Katkı Rehberi (`CONTRIBUTING.md`)

`kulturel-hegemonya-ve-iktidar`, kültürel hegemonya ve iktidar literatürünü İslami bir dünya görüşüyle süzmeyi amaçlayan **açık kaynak bir düşünce, tahlil ve inşa arşividir**. Her yeni makale, kuramcı incelemesi, vaka analizi, kitap özeti veya kavramsal düzeltme bu ortak birikimi zenginleştirir.

Katkıda bulunmadan önce reponun bilgi felsefesini ve 4 aşamalı okuma yöntemini anlamak için lütfen [METODOLOJI.md](./METODOLOJI.md) dosyasını okuyun.

---

## 1. Üslup ve İlmi Etik İlkeleri

Bu repo bir polemik mecrası değil, **ilmi bir tefekkür ve muhasebe** alanıdır. Gönderilen tüm içeriklerde şu ilkeler gözetilir:

1. **İlmi ve Tahlil Odaklı Dil:** Slogan, ajitasyon, hamaset veya yüzeysel genellemeler yerine; delile, kavrama ve somut örneğe dayanan serinkanlı bir üslup kullanılır.
2. **Yapıcı ve Hakaretten Uzak Üslup:** Kişileri, cemaatleri, kurumları veya farklı düşünce ekollerini hedef alan hakaret, alay, yaftalama ve tekfir diline kesinlikle yer verilmez. Eleştiri şahıslara değil, *fikirlere, mekanizmalara ve pratiklere* yönelir.
3. **Kaynaklı ve Doğrulanabilir Yazım:** Ayet, hadis, klasik İslam eserleri ve modern sosyal bilim metinlerine yapılan atıflarda mutlaka **birincil kaynak** (yazar, eser adı, mümkünse bölüm/sayfa veya hadis kaynağı) belirtilir. Doğrulanmamış internet alıntıları kullanılmaz.
4. **Dört Aşamalı Yönteme Sadakat:** Metinler yalnızca dışarıyı şikâyet etmekle kalmaz; **Teşhis → Süzgeç → Mukayese → İnşa** akışını gözetir ve Müslümanların kendi iç zaaflarına dair yapıcı bir *muhasebe* barındırır.
5. **Duru Türkçe ve Kavram Bilinci:** Yabancı terimler gerektiğinde parantez içinde orijinal hâliyle verilir *(örn. ortak duyu / common sense)*; metnin bütününde açık, anlaşılır ve akıcı bir Türkçe tercih edilir.

---

## 2. Nereye Ne Ekleyebilirsiniz?

Katkınızı içeriğin türüne göre ilgili klasöre yerleştirin:

| Katkı Türü | Hedef Konum | Örnek Konular |
| :--- | :--- | :--- |
| **Kavramsal Çerçeve & Yöntem** | `01-kavramsal-cerceve/` | Epistemoloji, rıza, fıtrat, örf, dil ve kavram haritaları |
| **Kuramcı veya Ekol İncelemesi** | `02-kuramcilar-ve-ekoller/` | Foucault, Bourdieu, Althusser, Baudrillard, Malik bin Nebi, Aliya vb. |
| **Hegemonya Araçları Analizi** | `03-hegemonya-araclari/` | Yapay zekâ ve algoritmalar, mimari-şehir, finans, müzik, oyun endüstrisi |
| **Aydın, Ulema ve Kurumlar** | `04-organik-aydin-ve-ulema/` | Vakıf modelleri, modern akademi, ilim halkaları, sivil toplum |
| **Güncel veya Tarihsel Vaka Analizi** | `05-vaka-analizleri/` | Belirli bir film/dizi akımı, eğitim politikası, tüketim ritüeli, dijital kampanya |
| **Kitap Özeti / Kaynakça Kaydı** | `okuma-listesi.md` *(veya ilgili klasör)* | "Bu kitaptan ne alabiliriz?" notuyla yeni eser önerileri |

---

## 3. İçerik Şablonları

Yeni bir dosya oluştururken aşağıdaki şablonlardan uygun olanı kullanabilirsiniz.

### A. Yeni Makale / Kavramsal Analiz Şablonu
*(Hedef: `01-kavramsal-cerceve/`, `03-hegemonya-araclari/`, `04-organik-aydin-ve-ulema/`)*

```markdown
# [Makale / Kavram Başlığı]

> *[Konunun özünü yansıtan kısa bir giriş cümlesi veya temel soru]*

## 1. Mesele Nedir? (Teşhis)
[Kavramın veya meselenin nesnel tanımı ve güncel hayattaki tezahürü.]

## 2. Mekanizma Nasıl İşliyor?
[Kültürel hegemonya, rıza üretimi, dil, estetik veya kurumsal boyutlarıyla tahlil.]

## 3. Epistemolojik Süzgeç ve İslami Mukayese
* **Ne Alabiliriz?** [Analitik kazanımlar]
* **Nerede Ayrışırız?** [Seküler/materyalist varsayımların tespiti]
* **İslam Düşüncesindeki Karşılığı:** [Fıtrat, adalet, örf, vakıf vb. kavramlarla mukayese]

## 4. Biz Buradan Ne Yapabiliriz? (İnşa ve Muhasebe)
* **Bireysel / Ailevi Düzeyde:** [...]
* **Kurumsal / Toplumsal Düzeyde:** [...]

## Kaynakça
* Yazar Adı, *Eser Adı*, Yayınevi, Yıl.
```

---

### B. Yeni Kuramcı / Ekol İncelemesi Şablonu
*(Hedef: `02-kuramcilar-ve-ekoller/`)*

```markdown
# [Kuramcı veya Ekol Adı]

**Dönem / Bağlam:** [Yaşadığı dönem ve düşünsel zemin]  
**Anahtar Kavramlar:** `[Kavram 1]`, `[Kavram 2]`, `[Kavram 3]`

## 1. Düşüncesinin Özeti (Teşhis)
[Kuramcının iktidar, kültür, bilgi veya toplum hakkındaki temel tezleri.]

## 2. Müslüman Bir Zihin Buradan Ne Alabilir?
[Modern dünyayı ve kültürel kuşatmayı anlamakta işimize yarayan tespitler.]

## 3. Sınırlar ve Ayrıştığımız Noktalar (Süzgeç)
[İslam'ın tevhid, vahiy, insan ve tarih tasavvuruyla çatışan noktalar.]

## 4. İslam Düşüncesiyle Mukayese
[İbn Haldun, Gazâlî, Aliya, Malik bin Nebi vb. ile benzerlik ve farklar.]

## 5. Çıkarılacak Somut Dersler (İnşa)
[Bugünün kültürel ve kurumsal inşası için 3-5 maddelik özet.]

## Temel Eserler ve Kaynakça
* Yazar Adı, *Eser Adı*, Çev. (varsa), Yayınevi, Yıl.
```

---

### C. Yeni Vaka Analizi Şablonu
*(Hedef: `05-vaka-analizleri/` — `05-vaka-analizleri/README.md` ile uyumludur)*

```markdown
# [Vaka Başlığı]

**Kategori:** [Medya / Eğitim / Tüketim / Şehir / Dijital Kültür / Tarih]  
**Kapsam:** [İncelenen olay, dönem veya fenomenin kısa sınırları]

## 1. Olay / Fenomen Nedir?
[Kısa, nesnel ve abartısız tanım.]

## 2. Hegemonya Mekanizması Nasıl İşliyor?
[Rıza üretimi, ortak duyu, dil, estetik, algoritma veya kurumsal araçların somut analizi.]

## 3. İslami Perspektiften Teşhis ve Muhasebe
[Fıtrat, ahlak ve hakikat ölçüsüyle değerlendirme; dış etkilerin yanında kendi iç zaaflarımızın tespiti.]

## 4. Biz Buradan Ne Alabilir, Ne Yapabiliriz?
[Şikâyette kalmayan, uygulanabilir ve somut öneriler.]

## Kaynaklar ve İleri Okuma
* [Haber, rapor, makale veya kitap kaynakları]
```

---

### D. Yeni Kitap Özeti / Okuma Listesi Kaydı Şablonu
*(Hedef: `okuma-listesi.md`)*

`okuma-listesi.md` dosyasına yeni bir eser eklerken mevcut formatı koruyun:

```markdown
* **Yazar Adı – *Kitap Adı***  
  *Ne alabiliriz?* [Bu kitabı okuyan Müslüman bir zihnin hangi soruya cevap bulacağını ve hangi süzgeçle okuması gerektiğini özetleyen 1-2 cümle.]
```

---

## 4. Teknik Katkı Süreci (Git & Pull Request)

1. **Fork & Klonla:** Repoyu kendi hesabınıza fork'layın ve yerel bilgisayarınıza klonlayın.
2. **Yeni Dal (Branch) Oluşturun:** Çalışma türüne uygun açıklayıcı bir dal adı seçin:
   * `analiz/konu-basligi` *(kavramsal makale veya araç analizi)*
   * `kuramci/dusunur-adi` *(yeni kuramcı veya ekol incelemesi)*
   * `vaka/vaka-basligi` *(yeni vaka analizi)*
   * `kaynak/kitap-veya-duzeltme` *(okuma listesi veya kaynakça katkısı)*
   * `duzeltme/kisa-aciklama` *(yazım, bağlantı veya biçim düzeltmesi)*
3. **Dosya Adlandırma Kuralları:**
   * Küçük harf, kelimeler arası tire (`kebab-case`) kullanın.
   * Dosya adlarında Türkçe özel karakter (`ç, ğ, ı, ö, ş, ü`) ve boşluk kullanmayın *(örn. `michel-foucault-ve-bilgi-iktidar.md`)*.
4. **Dizin Bağlantılarını Güncelleyin:** Yeni bir dosya eklediğinizde ilgili klasörün `README.md` dosyasındaki *İçindekiler* listesine bağlantısını ekleyin.
5. **Pull Request (PR) Açın:** PR açıklamasında katkınızın amacını, hangi boşluğu doldurduğunu ve kullandığınız temel kaynakları kısaca özetleyin.

---

## 5. Pull Request (PR) Kontrol Listesi

PR göndermeden önce aşağıdaki maddeleri kontrol edin:

- [ ] [METODOLOJI.md](./METODOLOJI.md) içindeki **Teşhis → Süzgeç → Mukayese → İnşa** yaklaşımına uygun mu?
- [ ] Üslup ilmi, yapıcı, hakaretten/yaftalamadan uzak ve öz-eleştiriye (*muhasebe*) açık mı?
- [ ] Ayet, hadis, kitap ve makale atıfları birincil/güvenilir kaynaklarla doğrulandı mı?
- [ ] Dosya adı `kebab-case` ve Türkçe karaktersiz mi? *(Örn. `yeni-analiz.md`)*
- [ ] İlgili klasörün `README.md` içindekiler bölümü güncellendi mi ve tüm göreli Markdown bağlantıları (`./...`) çalışıyor mu?
- [ ] Yazım, noktalama ve Markdown başlık hiyerarşisi (`#`, `##`, `###`) gözden geçirildi mi?
- [ ] Metin yalnızca eleştiriyle bitmiyor, somut ve uygulanabilir bir *inşa* teklifi içeriyor mu?
