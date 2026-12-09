# Billboard / Text Signage Video Forgery — ASTFD

Mevcut dataset generation projesi + bağımsız CPU detection prototipi. `scripts/`, `originals/`, `manipulated/`, `masks/`, `comparisons/` olduğu gibi korunmuştur. Algoritma açıklamaları: [docs/METHOD_TR.md](docs/METHOD_TR.md).

## Windows / VS Code
ZIP'i aç, `new-dimg-vids` klasörünü VS Code'da aç. Terminalde:

```powershell
py -m pip install -r requirements.txt
py -m unittest discover -s tests -v
py -m detection.run_detection inspect
```

Yeni inspect komutu yalnız mevcut dosya setlerini kontrol eder; eski `scripts/verify.py` mevcut olmayan pipeline kayıtlarını da arayabilir. Inspect tüm manipulated/mask karelerini tarar, metadata eşleşmesini, maskenin binary olmasını, çözünürlük/süre şartlarını ve aktif süreyi kontrol eder; orijinalin tamamını decode etmez. 25 video koşulu bu ZIP ile henüz karşılanmaz.

## Detection çalıştırma

```powershell
# Tek video, 6 yöntem, hızlı deneme
py -m detection.run_detection evaluate --video starbucks-sign --max-samples 12 --stride 10 --out detection_results/my_smoke
# 5 video, original + manipulated, tüm süre boyunca her 5. kare
py -m detection.run_detection evaluate --out detection_results/my_dev --save-masks
# Her kare, native çözünürlük (yavaş)
py -m detection.run_detection evaluate --stride 1 --max-side 0 --out detection_results/native --save-masks
# Sadece ASTFD, dataset veya ground truth gerekmez
py -m detection.run_detection detect --input manipulated/starbucks-sign_manip.mp4 --methods astfd --save-masks --out detection_results/blind
```

`--methods ela stc noise ssim fusion astfd` ile yöntemler seçilebilir. `--max-samples` ilk N örnekle sınırlı smoke test içindir. Her video ve her source için ayrı durum oluşturulur. Dışarıdan gelen tek video için `detect` komutu original ve mask klasörlerini okumaz.

Çıktılar: `summary_metrics.csv`, `per_video_metrics.csv`, `experiment.json`; video/source klasöründe `frame_metrics.csv`, `run.json`, bir örnek input, ground truth, yöntem başına heatmap, overlay, predicted mask; `--save-masks` ile FFV1 MKV (sadece örneklenen kareler, FPS=input_fps/stride). Tam frame eşleşmesi gerekiyorsa stride=1 kullanın. Native boyutlar korunur; inference default 720 long-side çözünürlüğünde. FFV1 codec yazılamazsa `--save-masks` olmadan deneyin. Çıktı için yeni dizin seçin; aynı dizin kullanılırsa dosyalar üzerine yazılır.

## Final deney protokolü (25 set tamamlanınca)
`docs/splits.example.json` dosyasını kopyalayıp gerçek benzersiz source ID'leri ile doldur; mevcut 5 ID development olarak kalmalı. Aynı kaynaktan varyantları ayrı split'lere ayırma. Örneğin 5 development / 5 validation / 15 test. Test verisini parametre seçimi için kullanma.

```powershell
py -m detection.run_detection calibrate --split validation --splits docs/splits.json --out detection_results/calibration
py -m detection.run_detection evaluate --split test --splits docs/splits.json --thresholds detection_results/calibration/thresholds.json --out detection_results/final_test --save-masks
py -m detection.run_detection ablate --split test --splits docs/splits.json --thresholds detection_results/calibration/thresholds.json --out detection_results/ablation
```

Calibration ve testte aynı `--stride` ve `--max-side` kullanılmalı. Ablation sırayla context, peak, weights, text, persistence, refine bileşenlerini kapatır; ASTFD'nin diğer parametreleri sabit kalır. Bu deney test sonucuna bakarak yeniden parametre seçmek için kullanılmamalı. Şu anda yalnız development verisi var; test/validation sonucu veya daha iyi performans iddiası yok.

## Yapı
- `detection/features.py`: ELA, motion compensation, STC, local SSIM, noise ve soft text prior.
- `detection/proposed.py`: yerel çevre karşılaştırması, güvenilirlik ağırlıkları, temporal peak ve persistence, binary mask refinement.
- `detection/engine.py`: blind inference; dataset erişimi yok.
- `detection/evaluate.py`: confusion counts ve metrikler.
- `detection/run_detection.py`: inspect/detect/evaluate/calibrate/ablate.
- `tests/`: küçük sentetik birim testleri.
- `detection_results/`: gerçek development deney çıktıları (teslim edilirse test sonucu diye sunmayın).

Üç literatür yöntemi basitleştirilmiş uyarlamadır, birebir makale implementasyonu değildir. Final raporu/sunum öncesi makaleleri inceleyip baseline kabulünü ve yöntemin katkısını öğretmenle netleştirin. Prototipin zayıf tespit performansı olması olasıdır; asıl amaç hata analizini yaparak geliştirmektir.
