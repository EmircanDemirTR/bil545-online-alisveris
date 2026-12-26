# Online alışverişte satın alma niyeti

BIL545 · Proje 1 ve Proje 2 · Üsküdar Üniversitesi · 2026–2027 Güz

**[Proje 1 sunumu · Videoyu izle](https://drive.google.com/file/d/1zAPelwQw08Z-EHJCs-KCqld-diXw6Mx4/view?usp=sharing)**

## Grup

| Grup | Öğrenci | Öğrenci no | İletişim |
|---|---|---|---|
| 7 | Emircan Demir | 264309006 | emircan.demir@st.uskudar.edu.tr |

Grup tipi 1–3 kişi, tek başıma çalışıyorum. Proje 1'de grup dağıldıktan sonra hoca mailde sadece Bölüm 2'yi yapmam gerektiğini söyledi. Bölüm 1'i de ben ekledim. Proje 2'de ortak bölümü ve üç bölümün tamamını yaptım.

## Soru

Konu 9.5. Tamamlanmış bir oturumun gezinme özeti, satın almayla biten oturumları ayırmaya yeter mi? Proje 2'de oturumların kendiliğinden gruplara ayrılıp ayrılmadığına, olağandışı oturumların modeli etkileyip etkilemediğine ve modelin farklı ziyaretçi gruplarında aynı ölçüde çalışıp çalışmadığına baktım.

## Veri

| | |
|---|---|
| Kaynak | [UCI Online Shoppers Purchasing Intention](https://doi.org/10.24432/C5F88Q) |
| Lisans | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Boyut | 12.330 oturum ve 17 öznitelik |
| Hedef | *Revenue*, oturumda satın alma olup olmadığı |

Modelde 12.330 oturumu ve *PageValues* dışındaki 16 özniteliği kullandım. Veri bu depoda yok. Defterler CSV'yi UCI'dan indiriyor.

## Depo yapısı

- *README.md* proje özeti
- [proje1/BIL545_Proje1_EmircanDemir.ipynb](proje1/BIL545_Proje1_EmircanDemir.ipynb) Proje 1 defteri
- [proje2/BIL545_Proje2_EmircanDemir.ipynb](proje2/BIL545_Proje2_EmircanDemir.ipynb) Proje 2 defteri
- *proje2/p1_ciktilar* Proje 1'de kaydedilen model ve protokol dosyası, Proje 2 defteri bunları kullanıyor

## Çalıştırma

Defteri Colab'da aç ([Proje 1](https://colab.research.google.com/github/EmircanDemirTR/bil545-online-alisveris/blob/main/proje1/BIL545_Proje1_EmircanDemir.ipynb) · [Proje 2](https://colab.research.google.com/github/EmircanDemirTR/bil545-online-alisveris/blob/main/proje2/BIL545_Proje2_EmircanDemir.ipynb)) ve **Çalışma zamanı → Tümünü çalıştır** seçeneğini kullan. Bağlantı açılmazsa defter indirilebilir ve Colab'a yüklenebilir. Sürümler ilk kod hücresinde yazdırılıyor. İki defter de scikit-learn 1.6.1 kullanıyor.

**Proje 1.** Yerelde Weka için Java gerekiyor. 2.5 hücresi temiz CSV'yi, model hattını ve deney ayarlarını *p1_ciktilar* klasörüne kaydediyor.

Kayıtlı çıktılar Colab çalıştırmasından.

**Proje 2.** Model ve protokol dosyası bu depodan iniyor. Kayıtlı çıktılar yerel çalıştırmadan, Proje 1'deki Colab sürümleriyle.

Colab tabloları veya grafikleri açamazsa defterlerin GitHub önizlemesi kullanılabilir. [Colab'ın çıktı ve çerez açıklaması](https://research.google.com/colaboratory/faq.html)

## Sonuç özeti

### Proje 1 · Bölüm 1

| 5 kat × 5 tekrar | AP (ortalama ± std) |
|---|---:|
| Dummy | 0,1547 ± 0,0002 |
| Lojistik regresyon, ana model | 0,3288 ± 0,0145 |
| Tüm veride ön işleme (yanlış) | 0,3289 ± 0,0146 |
| Sızıntı deneyi, satın almaları yalnız eğitimden kopyalama | 0,3238 ± 0,0136 |
| Sızıntı deneyi, satın almaları tüm veriden kopyalama (yanlış) | 0,3317 ± 0,0148 |

İlk beş katta rastgele ormanın AP'si doğru örneklemede **0,3596 ± 0,0132**, hatalı örneklemede **0,9828 ± 0,0039** oldu.

*PageValues* eklenince AP **0,6412 ± 0,0219** oldu. Değerin hangi dönemin işlemlerinden hesaplandığını bilmediğim için ana modele almadım. Weka'da J48'in 10 kat AP'si **0,2723 ± 0,0331**.

### Proje 1 · Bölüm 2

Geliştirme verisindeki 5 kat × 5 tekrarda rastgele orman **0,3820 ± 0,0211**, gradyan artırma **0,3744 ± 0,0214** AP aldı. Ayrı tuttuğum 2.466 oturumda varsayılan eşikteki hata oranları arasında anlamlı fark çıkmadı (McNemar, *p* = 0,7914). 5×2 AP karşılaştırmasında birleşik F testi de %5 düzeyinde anlamlı fark göstermedi (*p* = 0,0938). En yüksek ortalama AP'yi aldığı için Proje 2'ye rastgele ormanı aktardım.

Aktarım için seçilen karar eşiği **0,2314**. Eşiği geliştirme tahminlerinden seçtim ve tam değerini *p1_protokol.json* dosyasına kaydettim.

### Proje 2

**Proje 1'den düzeltilenler ve yeniden sınananlar** (25 kat, ortalama ± std)

- Eşik artık iç katlarda seçiliyor. F1 0,4273 ± 0,0179 iken 0,4263 ± 0,0169, duyarlılık 0,5578 ± 0,0270 iken 0,5945 ± 0,0531 oldu.
- Doğrulamadaki oturumların kopyaları eğitimden çıkınca AP 0,3820'den 0,3829'a geldi. Fark +0,0009 ± 0,0081.
- *BounceRates* ve *ExitRates* kararını yalnız geliştirme verisinde yeniden sınadım. İkisi olmadan AP 0,3578 ± 0,0229.

**Bölüm bulguları**

- **Kümeleme.** Dört küme alt örneklerde çok kararlı (0,998 ± 0,001) ama büyük ölçüde hangi sayfa türünün hiç görülmediğini kodluyor. Sayfa türleri arasındaki ilişkiyi bozduğum veride de kararlılık 0,996 ± 0,002. Doğal müşteri tipleri olduklarını söyleyemiyorum.
- **Aykırı gözlem.** Isolation Forest ile LOF (*k* = 20) ilk 20'de hiç kesişmedi. Isolation Forest'a göre en aykırı %1'i eğitimden çıkarınca AP farkı +0,0013 ± 0,0077, rastgele %1'i çıkarınca +0,0028 ± 0,0064.
- **Alt gruplar.** TPR yeni ziyaretçilerde 0,787 ± 0,020, geri dönenlerde 0,539 ± 0,026. İki grupta yanlış alarm eşitlenince bu üstünlük kayboluyor. Model en çok yazda zayıf (TPR 0,380 ± 0,027). Bölgeler arasında anlamlı fark bulamadım.

**Sınırlılıklar**

- Kullanıcı kimliği ve tam tarih yok. Kullanıcıya ya da zamana göre bölme yapılamadı.
- Veri tek mağazanın bir yılından, ocak ve nisan eksik.
- Sayfa sayıları ve süreler oturum bittikten sonraki toplamlar. Modelin oturum sürerken nasıl çalışacağını ölçemedim.

## Katkı beyanı

Konuyu ve veriyi ben seçtim.

| Proje | Çalıştığım alt başlıklar | Sunumda anlattığım alt başlık |
|---|---|---|
| Proje 1 | Bölüm 1 ve Bölüm 2'nin tamamı | 2.1–2.5 |
| Proje 2 | Ortak bölüm, 1.1–1.4, 2.1–2.3 ve 3.0–3.2'nin tamamı | Sunum videosu henüz eklenmedi |

## Yapay zekâ beyanı

**Proje 1.** Kod, deneylerin çalıştırılması ve yazıların düzenlenmesinde OpenAI Codex'ten yardım aldım.

**Proje 2.** Claude Code (Anthropic) ile kodları yazdım, deneyleri çalıştırdım ve metinlerin taslağını hazırladım. Deney planını ve sonuçları Codex CLI'a (OpenAI) inceletip eleştirilerine göre düzelttim.

## Kaynaklar

- [Sakar ve Kastro (2018), UCI veri seti](https://doi.org/10.24432/C5F88Q)
- [Sakar vd. (2019), satın alma niyeti çalışması](https://doi.org/10.1007/s00521-018-3523-0)
- [Kaufman vd. (2012), veri madenciliğinde sızıntı](https://doi.org/10.1145/2382577.2382579)
- [Dietterich (1998), sınıflandırma yöntemlerini karşılaştıran testler](https://doi.org/10.1162/089976698300017197)
- [Ben-Hur vd. (2002), kararlılığa dayalı küme sayısı](https://psb.stanford.edu/psb-online/proceedings/psb02/benhur.pdf)
- [Liu vd. (2008), Isolation Forest](https://doi.org/10.1109/ICDM.2008.17)
- [Mehrabi vd. (2021), makine öğrenmesinde yanlılık ve adillik](https://doi.org/10.1145/3457607)
- [Schubert vd. (2017), DBSCAN parametreleri](https://doi.org/10.1145/3068335)
- [Buchmüller vd. (2026), kümelerin dil modeliyle açıklanması](https://arxiv.org/abs/2601.10458)
