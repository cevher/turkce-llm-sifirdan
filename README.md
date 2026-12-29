# Türkçe LLM: Sıfırdan

Bir dil modelini, her satırını anlayarak, sıfırdan kurma yolculuğu. Hedef dil Türkçe.

Türkçe eklemeli bir dildir: `evlerimizden` tek kelimedir ama içinde dört ayrı anlam parçası taşır. İngilizce için tasarlanmış tokenizer'lar bu yapıyı genellikle anlamsız parçalara böler, `ş ç ğ ı İ ö ü` gibi harfler de sık sık sorun çıkarır. Bu depo, bu sorunları önce anlamayı, sonra ölçmeyi, sonra çözmeyi amaçlıyor.

**Öncelik sırası:** 1) derinlemesine öğrenmek, 2) araştırma (Türkçe tokenizer ve morfoloji), 3) paylaşım.

## Nasıl çalışılır?

| Klasör | İçerik |
| --- | --- |
| `dersler/` | Jupyter defterleri. Her derste `ders.ipynb` (boşluklu, `# TODO`) ve `cozum.ipynb` var. |
| `src/` | Oturan kavramların temiz `.py` hali. Bir kavramı derste kendin yazdıktan sonra buraya taşırsın. |
| `notlar/` | Kendi notların, sorular, okuma özetleri. |
| `veri/` | İndirilen büyük veri setleri. Git'e girmez. |

Kurallar basit: kodu kendin yazarsın, kontrol hücreleri seni doğrular, çözüme ancak gerçekten takılınca bakarsın, her dersin sonundaki "Anladın mı?" sorularını yanıtlamadan ilerlemezsin.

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
| 00 | [Bigram dil modeli](dersler/00_bigram/) | Türkçe `lower()` tuzağı, sayarak ve eğiterek bigram, kayıp ve perplexity, ünlü uyumu |

## Lisans

Kod [MIT](LICENSE) lisanslıdır. `dersler/00_bigram/isimler.txt`, [ausdevlabs/isimler](https://github.com/ausdevlabs/isimler) veri setinden (MIT) türetilmiştir.
