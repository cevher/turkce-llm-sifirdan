# Türkçe LLM: Sıfırdan

Bir dil modelini, her satırını anlayarak, sıfırdan kurma yolculuğu. Hedef dil Türkçe.

Türkçe eklemeli bir dildir: `evlerimizden` tek kelimedir ama içinde dört ayrı anlam parçası taşır. İngilizce için tasarlanmış tokenizer'lar bu yapıyı genellikle anlamsız parçalara böler, `ş ç ğ ı İ ö ü` gibi harfler de sık sık sorun çıkarır. Bu depo, bu sorunları önce anlamayı, sonra ölçmeyi, sonra çözmeyi amaçlıyor.

**Öncelik sırası:** 1) derinlemesine öğrenmek, 2) araştırma (Türkçe tokenizer ve morfoloji), 3) paylaşım.

## Nasıl çalışılır?

| Klasör | İçerik |
| --- | --- |
| `dersler/` | Jupyter defterleri. Her derste `ders.ipynb` (çalışır kod + sınamalar) ve `cozum.ipynb` var. |
| `src/` | Oturan kavramların temiz `.py` hali. Bir kavramı derste kendin yazdıktan sonra buraya taşırsın. |
| `notlar/` | Kendi notların, sorular, okuma özetleri. |
| `veri/` | İndirilen büyük veri setleri. Git'e girmez. |

### Ders formatı

Kodlar **hazır ve çalışır halde** gelir. Amaç kodu ezberden yazmak değil, ne yaptığını anlamak ve yanlış olduğunda fark edebilmek. Her derste şu sınamalar var:

| İşaret | Ne yapacaksın |
| --- | --- |
| 🔮 **Tahmin et** | Hücreyi çalıştırmadan önce sonucu tahmin et, sonra karşılaştır. |
| 🔧 **Değiştir** | Bir sayıyı ya da ayarı değiştir, sonucu yorumla. |
| ✏️ **Doldur** | En fazla 1 satırı düzelt ya da tamamla. Altındaki kontrol hücresi doğruluğunu söyler. |
| 🐞 **Hatayı bul** | Hata mesajı vermeyen ama yanlış sonuç üreten bir kodu incele. Yapay zekânın yazdığı kodu denetlemek için en önemli beceri. |

**Her ders öncekinin özetiyle başlar:** önceki derste ne yaptığımız, hangi sonuca vardığımız ve kullandığımız terimlerin birer cümlelik hatırlatması.

**Anlatım kuralı:** Yeni kavramlar teker teker gelir. Her terim ilk geçtiği yerde kalın yazılır, gündelik dille ve küçük, elle sayılabilir bir örnekle açıklanır. Bir tablonun sütunları tablodan önce tanıtılır.

Cevaplar her sınamanın altında kapalı kutularda durur. `cozum.ipynb` ✏️ sınamalarının çözümlerini ve sondaki **"Anladın mı?"** sorularının cevap anahtarını içerir. Bu 5 soruyu kendi cümlelerinle cevaplayamadan sonraki derse geçme; cevaplarını `notlar/` altına yaz.

Kurulum için: **[KURULUM.md](KURULUM.md)** (WSL2 Ubuntu + RTX 5070 Ti ve Colab).

## Yol haritası

Günde 2 saat varsayımıyla. Süreler tahmindir, anlamak hızdan önce gelir.

| Faz | Konu | Çıktı | Süre |
| --- | --- | --- | --- |
| **0** | Temeller: bigram, MLP, geri yayılım, attention, küçük GPT (nanoGPT tarzı) | Karakter seviyesinde çalışan küçük bir Türkçe GPT | 5-6 hafta |
| **1** | Tokenizer: BPE'yi sıfırdan yaz, Türkçe morfolojiyle karşılaştır | Kendi Türkçe tokenizer'ın ve ölçüm raporu. **Araştırmanın çekirdeği.** | 4 hafta |
| **2** | Veri: Türkçe web/Wikipedia derleme, temizleme, tekilleştirme | Temiz, belgelenmiş bir ön eğitim veri seti | 3 hafta |
| **3** | Ön eğitim: 50-125M parametre, RTX 5070 Ti (WSL2) üzerinde | Hugging Face'e yüklenmiş ilk Türkçe temel model | 4-5 hafta |
| **4** | Değerlendirme: perplexity, Türkçe benchmark'lar, hata analizi | Modelin neyi bilip neyi bilmediğinin raporu | 2 hafta |
| **5** | Son eğitim: SFT, DPO, GRPO (reasoning) | Uyarlanmış açık bir modelde (ör. Qwen) talimat takibi ve akıl yürütme | 5-6 hafta |
| **6** | Yazım: makale veya teknik rapor | SCI / TRDizin makalesi ya da kapsamlı bir yazı | açık uçlu |

## Dersler

| # | Ders | Konu |
| --- | --- | --- |
| 00 | [Bigram dil modeli](dersler/00_bigram/) | Türkçe `lower()` tuzağı, sayarak ve eğiterek bigram, kayıp ve perplexity, öğrenme hızı, ünlü uyumu |
| 01 | [MLP dil modeli](dersler/01_mlp/) | Embedding, gizli katman, mini-batch, ilk kayıp kontrolü, sayma tablosuyla yarış, ünlü uyumu testi, ezber |
| 02 | [Ağın içi](dersler/02_agin_ici/) | Gradyan ve geri yayılım (elle), doymuş tanh, başlangıç ölçeği (`5/3`), 10 katmanlı ağda sönen sinyal, az geçen harfler |

## Lisans

Kod [MIT](LICENSE) lisanslıdır. `dersler/00_bigram/isimler.txt`, [ausdevlabs/isimler](https://github.com/ausdevlabs/isimler) veri setinden (MIT) türetilmiştir.
