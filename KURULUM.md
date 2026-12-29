# Kurulum

İki ortam kullanacağız. **Ev bilgisayarı** (RTX 5070 Ti 16 GB, Windows içinde WSL2 + Ubuntu 26.04) asıl çalışma yerin. **Colab Pro** daha büyük GPU gerektiğinde ya da evde değilken.

> **Önemli:** RTX 5070 Ti, Blackwell mimarisinde (compute capability 12.0, `sm_120`). Eski PyTorch sürümleri bu kartı tanımaz: kart görünür ama ilk işlemde `no kernel image is available` hatası alırsın. İnternette "cu118" ya da "cu121" diyen eski rehberleri **uygulama.**

## A. WSL2 + Ubuntu 26.04 + RTX 5070 Ti

### Kafandaki resim

WSL2'de GPU şöyle çalışır: **sürücü yalnızca Windows'ta kurulu olur**, Windows onu Ubuntu'ya köprüler. PyTorch'un ihtiyaç duyduğu CUDA kütüphaneleri ise pip paketinin içinde gelir.

Bu yüzden Ubuntu içinde **asla** şunları kurma:
- `nvidia-driver-*` ya da `sudo ubuntu-drivers install` (Windows'tan gelen köprüyü bozar, `nvidia-smi` çalışmaz hale gelir)
- `cuda` ya da `cuda-drivers` meta paketleri (aynı sebep)
- Ayrı bir CUDA Toolkit (PyTorch için gerekmiyor)

### 1. Windows tarafı: sürücü ve WSL

1. [nvidia.com/drivers](https://www.nvidia.com/drivers) adresinden en güncel Game Ready ya da Studio sürücüsünü **Windows'a** kur.
2. Windows PowerShell'de WSL'in güncel olduğundan emin ol:
   ```powershell
   wsl --update
   wsl --list --verbose
   ```
   `Ubuntu-26.04` satırında `VERSION` sütunu **2** olmalı. 1 ise: `wsl --set-version Ubuntu-26.04 2`

### 2. Ubuntu içinde GPU'yu gör

Ubuntu terminalini aç:

```bash
nvidia-smi
```

Kartını ve sağ üstte `CUDA Version: 13.2` ya da daha yüksek bir sayı görmelisin. Bu komut Windows sürücüsünden gelir (`/usr/lib/wsl/lib/nvidia-smi`), Ubuntu'ya ayrıca bir şey kurmadın. Komut bulunamazsa ya da sayı düşükse sorun Windows'taki sürücüdedir, Ubuntu'da değil.

### 3. Python ve git

Ubuntu 26.04, Python 3.14 ile gelir. PyTorch 2.16 bunu destekliyor, ayrı Python kurmana gerek yok. Sadece sanal ortam paketi lazım:

```bash
sudo apt update
sudo apt install -y python3-venv python3-dev git
python3 --version   # Python 3.14.x
```

### 4. Depoyu klasörüne al

Çalışma klasörün `~/projeler/llm_turkish`. Önce içinde ne olduğuna bak:

```bash
ls -la ~/projeler/llm_turkish
```

Çıktıya göre üç durumdan biri:

**a) Klasör yok ya da boş** (sadece `.` ve `..` görünüyor):

```bash
mkdir -p ~/projeler
git clone https://github.com/cevher/turkce-llm-sifirdan.git ~/projeler/llm_turkish
```

**b) Klasörde dosyalar var** (eski denemeler, notlar vb.). İkisini karıştırma, eskisini kenara al:

```bash
mv ~/projeler/llm_turkish ~/projeler/llm_turkish_eski
git clone https://github.com/cevher/turkce-llm-sifirdan.git ~/projeler/llm_turkish
```

Sonra eski klasörden saklamak istediğin dosyaları tek tek yeni yere kopyala. Notları `notlar/`, veri dosyalarını `veri/` altına koy. Kopyalarken körü körüne `cp -r * ` yapma; ne taşıdığını bil. Eski bir `.venv` klasörü varsa onu **taşıma**, yenisini kuracağız. İçinde `.git` klasörü olan eski bir repo varsa da taşıma.

**c) Klasör zaten bu deponun bir klonu** (`git -C ~/projeler/llm_turkish remote -v` çıktısında `turkce-llm-sifirdan` görünüyor): sadece güncelle.

```bash
cd ~/projeler/llm_turkish && git pull
```

Bundan sonra klasör adı `llm_turkish`, GitHub'daki adı `turkce-llm-sifirdan`. Bu sorun değil, git klasör adıyla ilgilenmez.

> Depoyu **Linux dosya sisteminde** (`~/...`) tutmak doğru tercih. `/mnt/c/...` altında çalışmak dosya işlemlerini kat kat yavaşlatır, veri hazırlarken bunu çok hissedersin.

### 5. Sanal ortam ve paketler

```bash
cd ~/projeler/llm_turkish
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install torch
pip install -r requirements.txt
```

Linux'ta PyPI'daki varsayılan `torch` paketi zaten CUDA 13.2 sürümüdür, ayrıca adres vermene gerek yok. Satır başında `(.venv)` görüyorsan sanal ortamdasın; her yeni terminalde `source .venv/bin/activate` komutunu yeniden çalıştır.

### 6. Doğrula

```bash
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0)); print(torch.cuda.get_device_capability(0)); print((torch.randn(4096, 4096, device='cuda') @ torch.randn(4096, 4096, device='cuda')).sum().item())"
```

Beklenen:

```
2.16.0+cu132
True
NVIDIA GeForce RTX 5070 Ti
(12, 0)
<herhangi bir sayı>
```

| Görürsen | Anlamı | Çözüm |
| --- | --- | --- |
| Sürüm sonunda `+cpu` | CUDA'sız PyTorch kurulmuş | `pip uninstall -y torch && pip install torch` |
| `False` ama `nvidia-smi` çalışıyor | Sanal ortam dışındasın ya da yanlış torch | `which python` çıktısı `.venv` içini göstermeli |
| `nvidia-smi` de çalışmıyor | Windows sürücüsü ya da WSL sürümü sorunu | 1. adıma dön; Ubuntu'ya sürücü kurduysan kaldır |
| `no kernel image is available` | Eski PyTorch | 5. adımı tekrarla |

### 7. Editör: VS Code + WSL

1. Windows'a [VS Code](https://code.visualstudio.com/) kur, **WSL**, **Python** ve **Jupyter** eklentilerini ekle.
2. Ubuntu terminalinde:
   ```bash
   cd ~/projeler/llm_turkish
   code .
   ```
   VS Code sol altta `WSL: Ubuntu-26.04` yazarak açılır. Bu, kodun Linux'ta çalıştığı anlamına gelir.
3. `dersler/00_bigram/ders.ipynb` dosyasını aç, sağ üstten çekirdek olarak `.venv` seç.

VS Code istemiyorsan: sanal ortam açıkken `jupyter lab` yaz ve verdiği `http://localhost:8888/...` adresini Windows'taki tarayıcında aç.

### 8. Git kimliği

GitHub'a kendi notlarını ve çözümlerini göndereceksen bir kez:

```bash
git config --global user.name "Cevher"
git config --global user.email "GITHUB_EPOSTAN"
```

Push için en kolay yol GitHub CLI: `sudo apt install -y gh && gh auth login`.

### 9. Bellek (ileride lazım olacak)

WSL2 varsayılan olarak Windows RAM'inin yarısını kullanır. Ders 00 için yeterli. Faz 2'de büyük veri işlerken artırmamız gerekebilir; o zaman `C:\Users\<kullanıcı>\.wslconfig` dosyasını birlikte ayarlarız.

## B. Google Colab Pro

1. [colab.research.google.com](https://colab.research.google.com) > **Dosya > Not defterini aç > GitHub** sekmesine `cevher/turkce-llm-sifirdan` yaz ve dersi seç.
2. Kendi kopyanı kaydetmek için **Dosya > Drive'a kopya kaydet**.
3. GPU gerekirse **Çalışma zamanı > Çalışma zamanı türünü değiştir**. Ders 00 için gerekmez.

Colab'da PyTorch kurulu gelir. Ders defterleri gerekli veri dosyasını depodan kendisi indirir.

Dikkat: Colab oturumu kapanınca dosyalar silinir. Uzun eğitimlerde ağırlıkları Google Drive'a kaydedeceğiz; bunu 3. fazda kuracağız.

## Ek: WSL olmadan, doğrudan Windows

Gerekirse: Python 3.13 kur, `py -3.13 -m venv .venv`, `.\.venv\Scripts\Activate.ps1`, sonra **mutlaka** `pip install torch --index-url https://download.pytorch.org/whl/cu132` (Windows'ta varsayılan `pip install torch` CUDA'sız gelir), ardından `pip install -r requirements.txt`. Türkçe Windows'ta dosyaları `encoding="utf-8"` ile açmayı unutma.
