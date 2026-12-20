# Sıfır Atık Asistanı

T3 Gemstone O1 üzerinde, kameraya gösterilen atığı (plastik, cam, metal, kâğıt, organik) internet ve bulut olmadan tanıyıp doğru geri dönüşüm bölmesini açan uç yapay zekâ sistemi.

## Problem ve kullanım senaryosu

Geri dönüşüm kutularına yanlış atılan atıklar, ayrıştırılmış atığın tamamını kirletebilir ve geri kazanımı düşürür. Okul, kantin ve atölye gibi alanlarda kullanıcının "bu hangi kutuya gider?" sorusuna anında yanıt veren bir sistem, Sıfır Atık uygulamasını kolaylaştırır.

Çözüm neden uçta (kart üzerinde) çalışıyor:

- **Gizlilik ve bağımsızlık:** Kamera görüntüsü kartın dışına çıkmaz; internet ya da bulut aboneliği gerekmez.
- **Gecikme:** Karar milisaniyeler içinde verilir; bulut gidiş-dönüşü yoktur.
- **Maliyet ve enerji:** Tek kart, düşük güçte, kutunun içinde sürekli çalışabilir.

## Donanım düzeneği

- **Kart:** T3 Gemstone O1 (T3 Gemstone OS Minimal v2026.1, t3-gem-o1-edgeai 11.0)
- **Kamera:** Raspberry Pi Camera Module 3 (Sony IMX708, standart) – MIPI CSI0, 15→22 pin kablo; 1536×864 @60 FPS, kartın donanım ISP'si (`tiovxisp`) ile. IMX708 T3'ün resmî destek listesinde olmadığı için topluluk sürücüsü [muozka/gemstone-o1-imx708](https://github.com/muozka/gemstone-o1-imx708) kullanıldı (yalnızca canlı uygulama ve veri toplama için gereklidir; `degerlendir.sh` kamera kullanmaz). Otomatik odak olmadığından kamera tepsiden **[DOLDURUN: ~60]** cm yukarıdadır. Tepsiye yukarıdan bakar; sabit tek renk arka plan ve LED aydınlatma.
- **Eyleyici:** Servo motor; tek bir yönlendirici oluğu doğru bölmeye çevirir. Servo ya ESP32/ESP8266 üzerinden yerel Wi-Fi ile (`src/esp/atik_kapak/atik_kapak.ino`) ya da doğrudan kartın PWM pininden sürülür. **Yapay zekâ çıkarımının tamamı kartta yapılır; ESP yalnızca gelen komutla servoyu döndürür.**
- **Sensör (isteğe bağlı):** Kızılötesi engel sensörü (GPIO); tepside nesne yokken çıkarım yapılmaz.

![Düzenek](docs/duzenek.jpg)

## Kurulum ve çalıştırma

Referans ortam: T3 Gemstone OS Minimal v2026.1 (Ubuntu 22.04) + t3-gem-o1-edgeai 11.0.

Kurulum tamamlandıktan sonra uygulama internet bağlantısı olmadan çalışmalıdır.

```bash
# Kurulum (requirements.txt, apt.txt, varsa model dosyalarının indirilmesi ve kurulum.sh)
pip3 install -r takimlar/sifir-atik/requirements.txt      # Pillow, PyYAML
# Model dosyaları repoda: takimlar/sifir-atik/model/omurga (TI Model Zoo, SDK 11.0 için derlenmiş)
#                         takimlar/sifir-atik/model/siniflandirici.npz (bu proje için eğitilmiş)

# Uygulamayı çalıştırma (root: TIDL hızlandırıcısı için gerekli)
sudo su
source /opt/t3-edgeai-env
cd takimlar/sifir-atik
python3 src/canli.py --kamera imx708            # Camera Module 3 (önce: muozka/gemstone-o1-imx708 kur.sh)
# Tarayıcıda: http://<kart-ip>:8080

# test-seti/ ile değerlendirme (repo kök dizininden; degerlendir.sh'ı çalıştırır)
sudo python3 olcum/calistir.py --takim sifir-atik
```

Modeli yeniden üretmek için (kartta, root):

```bash
sudo bash model/hazirla.sh                             # TI Model Zoo'dan omurgayı kopyalar
python3 src/veri_topla.py --kamera imx708 --sinif plastik --adet 70   # her sınıf için eğitim fotoğrafları (veri/egitim/)
python3 training/ozellik_cikar.py                      # omurga özellikleri (TIDL) -> training/ozellikler.npz
python3 training/egit.py                               # sınıflandırıcı -> model/siniflandirici.npz
```

`training/ozellikler.npz` repodadır; `python3 training/egit.py` komutu fotoğraflar olmadan da sınıflandırıcıyı birebir yeniden üretir (sabit tohum).

## Model

- **Mimari:** İki aşamalı. (1) Omurga: RegNetX-200MF (TI Model Zoo `ONR-CL-6360-regNetx-200mf`, ImageNet ön eğitimli, giriş 224×224, 8 bit TIDL); (2) bu projede eğitilen softmax (çok sınıflı lojistik) regresyon sınıflandırıcısı (1000 → 6).
- **Model biçimi:** ONNX + TIDL artefaktları (omurga), NumPy `.npz` (sınıflandırıcı)
- **Model dosyaları:** `model/omurga/` ve `model/siniflandirici.npz` (repoda)
- **Görev türü:** Görüntü sınıflandırma (6 sınıf: plastik, cam, metal, kagit, organik, bos)
- **Başarım metriği ve gerekçesi:** Macro-F1. Sınıflar dengesiz olabilir ve yanlış kutuya atılan her sınıfın maliyeti benzerdir; macro-F1 her sınıfa eşit ağırlık verir, az örnekli sınıftaki hatayı gizlemez. Ek olarak doğruluk, sınıf başına F1, FPS ve gecikme raporlanır.
- **Eğitim verisi:** Kartın kendi kamerasıyla, yarışma süresince toplanan **[DOLDURUN: N]** fotoğraf (sınıf başına **[DOLDURUN]**), JPEG 640×360, klasör adıyla etiketli. Ev/okul atıkları (şişe, kutu, kâğıt, meyve kabuğu vb.); insan görüntüsü içermez. Veri artırma: yatay ayna ve parlaklık değişimi (her fotoğraftan 3 örnek). Ham fotoğraflar paylaşılmamıştır; çıkarılan özellikler `training/ozellikler.npz` içindedir.
- **Test verisi:** `test-seti/` – **[DOLDURUN: N]** görüntü, sınıflandırma biçimi (`siniflar.txt` + `goruntuler/<sinif>/`). Eğitim verisinden **farklı gün ve farklı nesnelerle**, ayrı bir oturumda çekilmiştir; hiçbir test nesnesi eğitimde kullanılmamıştır.
- **Eğitim süreci:** Omurga dondurulmuştur (ince ayar yok). Sınıflandırıcı NumPy ile, sınıf dengeli ağırlıklı softmax regresyonu olarak Adam ile eğitilir; L2 katsayısı, aynı fotoğrafın artırılmış kopyaları aynı katta kalacak şekilde gruplu 5 katlı çapraz doğrulamayla seçilir (`training/egit.py`, rapor: `training/egitim_raporu.json`). Eğitim kartın CPU'sunda birkaç dakika sürer.
- **Hızlandırıcıya derleme:** Omurga, TI tarafından SDK 11.0 için derlenmiş hazır TIDL artefaktlarıyla kullanılır (kartta derleme yapılamaz; sürüm uyumsuzluğu riskini ortadan kaldırmak için resmî artefaktlar tercih edildi).
- **Hızlandırıcıda / CPU'da çalışan kısım:** Hızlandırıcıda (C7x DSP + MMA, `TIDLExecutionProvider`): RegNetX-200MF omurgasının tamamı – **[DOLDURUN: `python3 src/hizlandirici_raporu.py` çıktısı: alt grafik sayısı / düğüm sayısı]**. CPU'da (Cortex-A53): görüntü ölçekleme/kırpma (Pillow), standartlaştırma ve softmax sınıflandırıcı (NumPy), karar oylaması.
- **Hazır model kullanıldıysa:** TI Edge AI Model Zoo – RegNetX-200MF (`ONR-CL-6360-regNetx-200mf`), TI Model Zoo lisans koşullarına tabidir (bkz. Takım ve lisans).

## Sonuçlar

`sudo python3 olcum/calistir.py --takim sifir-atik` ile `test-seti/` üzerinde (sonuc.json):

| | Değer |
|---|---|
| Macro-F1 | **[DOLDURUN]** |
| Doğruluk | **[DOLDURUN]** |
| FPS | **[DOLDURUN]** |
| Gecikme ortalama / p95 (ms) | **[DOLDURUN]** |

Hızlandırıcılı ve yalnız CPU karşılaştırması (`sonuc.json` → `ek_metrikler`): çıkarım süresi TIDL **[DOLDURUN: cikarim_ort_ms]** ms / CPU **[DOLDURUN: cpu_cikarim_ort_ms]** ms → **[DOLDURUN: hizlanma_cikarim_kat]** kat hızlanma; macro-F1 TIDL **[DOLDURUN]** / CPU **[DOLDURUN: cpu_macro_f1]**. Fark, sınıflandırıcının 8 bit TIDL özellikleriyle eğitilmesinden, CPU'da ise kayan noktalı modelin kullanılmasından kaynaklanır.

## Demo videosu

**[DOLDURUN: YouTube bağlantısı (liste dışı)]**

Video, kartı, kamerayı ve servoyu tek, kesintisiz çekimde gösterir; eğitimde ve test setinde hiç kullanılmamış yeni atıklar canlı olarak tepsiye konur ve sistemin doğru bölmeyi seçtiği tarayıcı ekranında ve servo hareketinde görülür.

## Bu yarışmadaki katkı

Proje bu yarışma için geliştirilmiştir.

## Kullanılan yapay zekâ araçları

Claude (Anthropic): proje fikrinin değerlendirilmesi, kodun (veri toplama, özellik çıkarma, eğitim, değerlendirme, canlı uygulama, ESP kodu) taslağının yazılması ve dokümantasyon. Kod kartta takım tarafından denenmiş ve düzenlenmiştir. **[DOLDURUN: başka araç kullandıysanız ekleyin]**

## Takım ve lisans

- **Takım:** sifir-atik
- **Takım Kaptanı:** **[DOLDURUN: GitHub kullanıcı adı]**
- **Üyeler:** **[DOLDURUN: GitHub kullanıcı adları]**
- **Danışman:** **[DOLDURUN: var / yok; lise takımları için zorunludur]**
- **Lisans:** Bu repodaki çalışmalar referans repodaki lisans koşullarına tabidir; [LICENSE](LICENSE) dosyasına bakın.
- **Üçüncü taraf model, veri seti ve kütüphaneler:** TI Edge AI Model Zoo RegNetX-200MF (ImageNet ile ön eğitimli; lisans: **[DOLDURUN: github.com/TexasInstruments/edgeai-tensorlab → edgeai-modelzoo LICENSE]**) · ONNX Runtime + TIDL (TI, referans ortam) · NumPy (BSD-3-Clause) · Pillow (MIT-CMU) · PyYAML (MIT) · IMX708 topluluk sürücüsü ve kurulum betikleri: muozka/gemstone-o1-imx708 (sürücü GPL-2.0, betikler Apache-2.0; yalnızca kamera için, repoya dahil değildir) · ESP32Servo / ESP8266 Arduino çekirdeği (yalnızca ESP kodu; kendi lisansları). Eğitim ve test verisi takım tarafından toplanmıştır.
