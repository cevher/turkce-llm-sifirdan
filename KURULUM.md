# Kurulum

İki ortam kullanacağız. **Ev bilgisayarı** (RTX 5070 Ti, 16 GB) asıl çalışma yerin. **Colab Pro** daha büyük GPU gerektiğinde ya da evde değilken.

> **Önemli:** RTX 5070 Ti, Blackwell mimarisinde (compute capability 12.0, `sm_120`). Eski PyTorch sürümleri ve eski CUDA paketleri bu kartı tanımaz; kart görünür ama ilk işlemde `no kernel image is available` hatası alırsın. Aşağıdaki adımlar bunu önler. İnternette "cu118" ya da "cu121" diyen eski rehberleri **uygulama.**

## A. Windows + RTX 5070 Ti

### 1. NVIDIA sürücüsü

PyTorch'un CUDA kütüphaneleri pip paketinin içinde gelir. **Ayrıca CUDA Toolkit kurmana gerek yok.** Gereken tek şey güncel bir sürücü.

1. [nvidia.com/drivers](https://www.nvidia.com/drivers) adresinden en güncel Game Ready ya da Studio sürücüsünü kur.
2. PowerShell aç ve çalıştır:
   ```powershell
   nvidia-smi
   ```
3. Sağ üstte `CUDA Version: 13.2` ya da daha yüksek bir sayı görmelisin. Bu sayı sürücünün desteklediği **en yüksek** CUDA sürümüdür. Daha düşükse sürücüyü güncelle.

### 2. Python

1. [python.org/downloads/windows](https://www.python.org/downloads/windows/) adresinden **Python 3.13** (64-bit) indir.
2. Kurulumda **"Add python.exe to PATH"** kutusunu işaretle.
3. Kontrol:
   ```powershell
   py -3.13 --version
   ```

Neden 3.13? PyTorch 2.16 Python 3.11-3.15'i destekliyor. 3.13 hem yeterince yeni hem de kütüphanelerin hepsinde sorunsuz. En yeni sürüm genellikle bazı paketlerde gecikir.

### 3. Depoyu indir ve sanal ortam kur

Git yoksa önce [git-scm.com](https://git-scm.com/download/win) adresinden kur.

```powershell
cd $HOME\Documents
git clone https://github.com/cevher/turkce-llm-sifirdan.git
cd turkce-llm-sifirdan
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

`Activate.ps1` "running scripts is disabled" hatası verirse bir kez şunu çalıştır, sonra tekrar dene:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Satırın başında `(.venv)` görüyorsan sanal ortamdasın. Her yeni terminalde `Activate.ps1` komutunu yeniden çalıştırman gerekir.

### 4. PyTorch (CUDA 13.2)

**Sıra önemli:** önce PyTorch, sonra diğer paketler. Ters sırada kurarsan pip CUDA'sız sürümü çekebilir.

```powershell
pip install torch --index-url https://download.pytorch.org/whl/cu132
pip install -r requirements.txt
```

Bu komut PyTorch 2.16 içindir. Aylar sonra kuruyorsan [pytorch.org/get-started/locally](https://pytorch.org/get-started/locally/) sayfasında Windows / Pip / CUDA seçip oradaki komutu kullan.

### 5. Doğrula

```powershell
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0)); print(torch.cuda.get_device_capability(0)); print((torch.randn(4096, 4096, device='cuda') @ torch.randn(4096, 4096, device='cuda')).sum().item())"
```

Beklenen çıktı:

```
2.16.0+cu132
True
NVIDIA GeForce RTX 5070 Ti
(12, 0)
<herhangi bir sayı>
```

| Görürsen | Anlamı | Çözüm |
| --- | --- | --- |
| Sürüm sonunda `+cpu` | CUDA'sız PyTorch kurulmuş | `pip uninstall torch` ve 4. adımı tekrarla |
| `False` | Sürücü eski ya da PyTorch CUDA'sız | `nvidia-smi` çıktısını kontrol et |
| `no kernel image is available` | PyTorch bu kartı desteklemiyor | Eski bir sürüm kurulmuş; 4. adımı tekrarla |

### 6. Jupyter ve VS Code

İki yol var, birini seç:

- **VS Code (önerilen):** [code.visualstudio.com](https://code.visualstudio.com/) kur, Python ve Jupyter eklentilerini ekle. Depo klasörünü aç, `dersler/00_bigram/ders.ipynb` dosyasını aç, sağ üstten çekirdek olarak `.venv` seç.
- **JupyterLab:** sanal ortam açıkken `jupyter lab` yaz, tarayıcıda açılır.

### 7. Türkçe Windows'a özel not

Türkçe Windows, Python 3.14 ve öncesinde dosyaları varsayılan olarak `cp1254` ile açar. Ders 00 bunu anlatıyor. Kısa kural: dosya açarken **her zaman** `encoding="utf-8"` yaz. Ek güvence için bir kez şunu çalıştırabilirsin, Python'u her yerde UTF-8 moduna alır:

```powershell
setx PYTHONUTF8 1
```

(Terminali kapatıp açman gerekir.)

## B. Google Colab Pro

1. [colab.research.google.com](https://colab.research.google.com) > **Dosya > Not defterini aç > GitHub** sekmesine `cevher/turkce-llm-sifirdan` yaz ve dersi seç.
2. Kendi kopyanı kaydetmek için **Dosya > Drive'a kopya kaydet**.
3. GPU gerekirse **Çalışma zamanı > Çalışma zamanı türünü değiştir**. Ders 00 için gerekmez.

Colab'da PyTorch kurulu gelir, bir şey yüklemen gerekmez. Ders defterleri gerekli veri dosyasını depodan kendisi indirir.

Dikkat: Colab oturumu kapanınca dosyalar silinir. Uzun eğitimlerde ağırlıkları Google Drive'a kaydedeceğiz; bunu 3. fazda kuracağız.
