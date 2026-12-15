> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# bist-hisse-puanlama

🇹🇷 **Türkçe** | 🇬🇧 [English](README.en.md)

A [Claude](https://claude) skill that scores Borsa İstanbul (BIST) companies out of 100 against 9 fundamental criteria.

> ⚠️ This skill is an analysis tool; it does not offer investment advice. The scores it produces are not enough on their own to decide whether to buy or sell.

## What does it do?

Give Claude a ticker or a company name (e.g. `THYAO` or "Tüpraş") and the skill will:

1. Pull the company's full financial statements from İş Yatırım's financial statement service; collect multiples and sector data from İş Yatırım, Fintables and Stockanalysis, and fall back to KAP when the sources disagree.
2. Apply more than 20 reliability rules to the data and screen the company for legal risk (see below).
3. Write the raw data to a JSON file and score it with a deterministic Python script (`scripts/puanla.py`). The same data always produces the same score.
4. Assign a band based on the total score and the veto rules: **Strong candidate**, **Watch**, **No opportunity**, or **Not assessable** if there is legal risk.
5. Report the result in a table along with sources, risks and data notes, closing with a plain 2–3 sentence summary for readers without a technical background.
6. If you want, also turn the report into a shareable one-page **report card**: score scale, warnings, a breakdown of the 9 criteria and the plain summary all on one page (when Artifacts is enabled in Claude).

For current (v3.2) scores, a 14-stock test input: [`examples/test-14-hisse-v3.2.json`](examples/test-14-hisse-v3.2.json). Older company reports produced with 2.x versions live in the [`examples/eski-2x/`](examples/eski-2x/) folder; they do not match current scores.

### Why does it exist?

General-purpose stock screeners get Turkish data wrong. Non-bank companies have been inflation-adjusting their statements since the end of 2023, and a significant share of their profits comes from monetary position gains that never turn into cash. As of October 2026, 41 listed companies keep their books in USD or EUR, and data sites define items like EBITDA differently. Every rule in this skill was born from a real mistake a previous version made on a real company.

## Example output

Optional report card (SISE, 30.09.2026 balance sheet, analysis date 28.11.2026):

<a href="assets/ornek-rapor-karti.png"><img src="assets/ornek-rapor-karti.png" alt="SISE report card: 42/100, No opportunity; warnings, 9-criteria breakdown and plain summary" width="560"></a>

*This is an analysis, not investment advice. The image is an example produced with the data as of the stated date.*

The report table in the chat looks like this. MGROS with v3.2 (September 2026 balance sheet). All of the company's profit over the last 12 months comes from inflation accounting gains, while its operations are loss-making. The skill catches this: the P/E and ROE items score 0 and the band is capped.

| Group | Item | Max | Score |
|---|---|---|---|
| Valuation | P/E – historical | 6 | 0 (operating loss) |
| Valuation | P/E – sector | 6 | excluded (4 values go into the median) |
| Valuation | EV/EBITDA – historical / sector | 12 | excluded (outlier year, definition difference) |
| Valuation | P/B – historical / sector | 11 | 11 |
| Profitability | ROE | 15 | 0 (operating loss) |
| Profitability | Piotroski F-Score (6/9) | 15 | 9 |
| Cash/Balance sheet | FCF yield (11.4% after rent) | 8 | 8 |
| Cash/Balance sheet | FCF stability | 5 | 5 |
| Cash/Balance sheet | Net debt/EBITDA (0.40) | 12 | 9.6 |
| Stability | Profit / dividend stability | 10 | 9 |
| | **Total (scaled to 100)** | | **63 – Watch** |
Notlar: "Faaliyet zararı – bant en fazla İzle", "Net parasal pozisyon kazancı kârın %476'sı; kazanç hariç şirket zararda", "FD/FAVÖK tanım farkı: kendi hesap 7,75, Fintables 2,34".

Kısaca: "Şirket asıl işinden şu an zarar ediyor; tablolardaki kârın tamamı enflasyon muhasebesinden gelen kâğıt üstü bir kazanç. Buna karşılık borcu az ve nakit üretiyor, bu yüzden puanı orta seviyede. Asıl işinin yeniden kâra geçip geçmediğini bir sonraki bilançoda görmek gerekir."

## Kriterler

| Grup | Kriter | Puan | Nasıl ölçülür |
|---|---|---|---|
| Değerleme (35) | F/K | 12 | Şirketin tarihsel medyanına (6) ve sektör medyanına (6) göre |
| | FD/FAVÖK | 12 | Tarihsel (6) + sektör (6) |
| | PD/DD | 11 | Tarihsel (5,5) + sektör (5,5) |
| Kârlılık ve kalite (30) | ROE | 15 | Mutlak (7,5) + sektöre göre (7,5) |
| | Piotroski F-Skoru | 15 | 9 maddelik bilanço kalitesi testi |
| Nakit ve bilanço (25) | Serbest nakit akışı | 13 | SNA verimi (8) + son 3 yılın istikrarı (5) |
| | Net borç / FAVÖK | 12 | Kaldıraç bantları; net nakit tam puan alır |
| İstikrar (10) | Kâr istikrarı | 6 | Son 5 tam yılın kaçında kâr edildi |
| | Temettü sürekliliği | 4 | Aynı 5 yılın kaçının kârından nakit temettü dağıtıldı |

Bütün eşikler [`SKILL.md`](SKILL.md) dosyasında ve betikte yazılıdır. Güncel sürüm: **v3.3.1** ([değişiklik günlüğü](CHANGELOG.md)).

## Bantlar ve vetolar

| Toplam puan | Bant |
|---|---|
| 75–100 | Güçlü aday |
| 55–74 | İzle |
| 0–54 | Fırsat yok |
| — | Değerlendirilemez (hukuki veya yönetim riski; puan geçersiz) |

Her kriterde sektör ve kendi geçmiş ortalamasında duran bir şirket yaklaşık 54 puan alır. 75 ve üstü için kriterlerin çoğunda ortalamanın belirgin şekilde üstünde olmak gerekir.

Kalemler kademeli puanlandığı için küçük bir fiyat hareketi bir kalemi eşiğin öbür yanına geçirebilir. Betik, bir eşiğe %5'ten yakın kalemleri "Sınırda kalem" notuyla ve eşiğin öbür yanındaki puanıyla raporlar; bu kalemler yüzünden toplam başka bir banda taşınabiliyorsa "Bant duyarlı" uyarısı verir.

Toplam puan ne olursa olsun:
- Şirkete veya hâkim ortağına kayyum atanmışsa, SPK suç duyurusu veya işlem yasağı varsa ya da payda borsa tedbiri uygulanıyorsa sonuç **Değerlendirilemez** olur.
- Özkaynak negatifse sonuç **Fırsat yok** olur.
- Son 12 ayda hâkim ortak veya üst yönetim hakkında adli tedbir (mal varlığı tedbiri, yurt dışı çıkış yasağı, gözaltı vb.) verilmişse, tedbir kaldırılmış olsa bile bant en fazla **İzle** olabilir.
- Son 4 çeyrekte net zarar varsa, son 12 ayda faaliyet zararı varsa (kârın tamamı faaliyet dışı kalemlerden geliyorsa), Net borç/FAVÖK puanı 0 ise, Piotroski F-Skoru 2 veya altındaysa, veri bayatsa (aşağıda kural 13) ya da halka açık payların büyük kısmı tasfiyedeki fonlardaysa (kural 15) bant en fazla **İzle** olabilir.

## Veri güvenilirliği kuralları

Önceki sürümlerin gerçek şirketlerde yaptığı hatalardan çıkarıldı:

1. **Gerçek son 12 ay:** Dokuz ayı yıllıklandırmak yerine "bu yılın dönemi + geçen yılın tamamı − geçen yılın aynı dönemi" kullanılır.
2. **Çapraz kontrol:** Net kâr hem KAP'tan hem piyasa değeri ÷ F/K'dan hesaplanır; %10'dan fazla fark varsa rapor uyarı verir.
3. **Döngüsel zirve:** Son 12 ay kârı pozitifse ve hem son tam yılın hem son 4 yılın medyanının 2 katını aşarsa F/K, ROE ve FD/FAVÖK normalize (medyan) kârla hesaplanır. Rafineri, havayolu, demir-çelik gibi döngüsel şirketlerin zirvede ucuz görünmesini engeller.
4. **Enflasyon muhasebesi ve uç yıllar:** TL kullanan şirketlerde tarihsel medyan yalnızca 2023 sonrası (TMS 29 uygulanan) yıllardan hesaplanır. Kârın veya FAVÖK'ün neredeyse sıfır olduğu yıllar (F/K > 50, FD/FAVÖK > 30) medyana girmez.
5. **Sektör medyanı:** Şirket, bağlı ortaklıkları ve hâkim ortağı hariç tutulur; F/K ve FD/FAVÖK medyanına yalnızca pozitif değerler girer. Sektörde 8'den az rakip varsa ya da bir çarpanın medyanına 5'ten az değer giriyorsa o sektör kıyası yapılmaz. Sektör ROE medyanı yalnızca kâr eden rakiplerden hesaplanır.
6. **Döviz bazlı şirketler:** Fonksiyonel para birimi her şirkette kontrol edilir (ör. THYAO ve EREGL USD, TAVHL EUR). Bu şirketlerde Net borç/FAVÖK şirketin kendi para birimindeki rakamlarla hesaplanır, çünkü TL'ye çevrilmiş oran kur farkı yüzünden şişer.
7. **Enflasyon düzeltmesi:** Eski yıllar, TÜİK'in TÜFE değişim oranları zincirlenerek son dönemin parasına taşınır. Hesaplanan faktör İş Yatırım'ın kendi düzeltmesiyle karşılaştırılarak doğrulanır; tarihsel hesaplarda kullanılan eski yıl sonları da şirketin açıkladığı ham rakamlarla kontrol edilir.
8. **Tek FAVÖK tanımı:** FAVÖK her şirkette faaliyet kârı + amortisman olarak hesaplanır; sitelerin farklı FAVÖK tanımları yalnızca çapraz kontrol için kullanılır.
9. **İmtiyaz şirketleri:** Yatırımların çoğu sabit sermaye kaleminin dışında kaydediliyorsa (elektrik dağıtımı, otoyol, havalimanı), serbest nakit akışı yatırım faaliyetlerinin tamamı düşülerek hesaplanır. Finansal yatırım alımları bu hesaptan önce ayıklanır.
10. **Aynı kaynak ilkesi:** Güncel bir çarpan yalnızca aynı tanımla hesaplanmış geçmiş ve sektör değerleriyle kıyaslanır. İki kaynağın değeri %30'dan fazla saparsa (ör. sitelerin FAVÖK'e diğer faaliyet gelir ve giderlerini katmaması yüzünden) sektör kıyası yapılmaz.
11. **Enflasyon muhasebesi kazancı:** Net parasal pozisyon kazancı konsolide net kârın yarısını aşarsa rapor uyarı verir ve kazanç hariç F/K'yı gösterir (kazanç kârı aşıyorsa "kazanç hariç zarar"). Kâr faaliyet kaynaklıysa (faaliyet kârı ÷ vergi öncesi kâr ≥ 0,8) kazanç finansman giderleriyle dengelendiği için uyarı yerine bilgi notu verilir.
12. **Hukuki risk:** Her şirkette kayyum, SPK yaptırımı ve borsa tedbiri taraması yapılır. Bulunursa finansal tablolar şirketin gerçek durumunu göstermeyebileceği için puan geçersiz sayılır. Hâkim ortak veya yönetim hakkında daha hafif adli tedbirler (yurt dışı çıkış yasağı, mal varlığı tedbiri) uyarı verir ve bandı sınırlar.
13. **Bayat veri:** Bilanço döneminden sonra fiyat yarıdan fazla düştüyse ya da yeni tablo gecikmişse eski rakamlar şirketi olduğundan ucuz gösterir; rapor uyarı verir ve bandı sınırlar.
14. **Kâr kalitesi:** Faaliyet kârı vergi öncesi kârın yarısından azsa rapor uyarı verir; faaliyet zararı varsa F/K ve ROE 0 puan alır ve bant sınırlanır. Kârın bir kısmı vergi gelirinden geliyorsa da uyarı verilir.
15. **Fon yoğunlaşması:** Aynı portföy şirketinin fonları halka açık payların %20'sinden fazlasını tutuyorsa rapor uyarı verir; fonlar tasfiyedeyse zorunlu satış riski nedeniyle bant sınırlanır.
16. **Kira ödemeleri:** Serbest nakit akışından kira anapara ödemeleri düşülür; havayolu, perakende ve telekom şirketleri olduğundan güçlü görünmez.
17. **Azınlık payları:** Azınlık payları özkaynağın %20'sini aşarsa FD ve SNA verimi azınlık payları eklenerek hesaplanır.
18. **Konsolidasyon değişikliği:** Önemli bir bağlı ortaklık konsolidasyona girip çıktıysa uyarı verilir.
19. **Dönem içi seyrelme:** Son tam yıldan sonra bedelli artırım veya dönüştürmeyle pay sayısı arttıysa Piotroski'nin 7. testi başarısız sayılır.
20. **Halka açıklık:** Halka açıklık %15'in altındaysa likidite notu verilir.

Ayrıca banka, sigorta, faktoring ve leasing şirketlerinde ve banka konsolide eden holdinglerde (ör. Koç, Sabancı) FD/FAVÖK, Piotroski, SNA ve Net borç/FAVÖK hesaplanmaz; kalan puan 100'e ölçeklenir. Holdinglerde solo net nakit ve net aktif değer iskontosu bilgi olarak raporlanır. Bu hesaplanmayan kalemler eksik veri sayılmaz. Eksik veriler tahmin edilmez: bulunamayan kalemler şirkete uygulanan puan evreninin %25'ini (sanayi şirketlerinde 100 üzerinden 25 puan, finansal şirketlerde kalan 48 puan üzerinden 12 puan) aşmıyorsa kalan puan ölçeklenir, aşıyorsa sonuç "Yetersiz veri" olur.

## Kurulum

### Claude uygulaması (claude.ai / masaüstü)

1. **İndirin:** [Son sürüm](../../releases/latest) sayfasından `bist-hisse-puanlama.zip` dosyasını indirin (ZIP'i açmayın).
2. **Yükleyin:** Claude'da sol menüden **Eklentiler** sayfasını açın (ya da **Ayarlar → Eklentiler → Eklentilere göz at**). Sağ üstteki **Ekle → Eklenti yükle** seçeneğine tıklayın ve ZIP dosyasını açılan alana bırakın. Yüklenen skill **Ayarlar → Eklentiler** sayfasında "Skill · Sizin tarafınızdan" olarak görünür.
3. **Kontrol edin:**
   - **Ayarlar → Yetenekler → Dosya oluşturma ve düzenleme** açık olmalı. Skill'ler bu ayar olmadan çalışmaz; puanı hesaplayan Python betiği de bununla çalışır.
   - Sohbette **web araması** açık olmalı; skill verileri İş Yatırım, Fintables ve KAP'tan toplar.
   - Sektör verisi için tarayıcı gerekir (Fintables rakip analizi sayfası). Masaüstü uygulamasında **Ayarlar → Yetenekler → Tercih edilen tarayıcı** ayarından yerleşik tarayıcı ya da Claude in Chrome seçilebilir. Tarayıcı yoksa sektör kalemleri hariç tutulur (bkz. Bilinen sınırlamalar).

Hazır. Yeni bir sohbette `THYAO'yu puanla` yazın.

### Claude Code (masaüstü uygulamasındaki Code sekmesi dahil)

Tek komutla kişisel skill klasörünüze kurun:

```bash
git clone https://github.com/zikreddindurmuss/bist-hisse-puanlama.git ~/.claude/skills/bist-hisse-puanlama
```

Windows PowerShell'de:

```powershell
git clone https://github.com/zikreddindurmuss/bist-hisse-puanlama.git "$HOME\.claude\skills\bist-hisse-puanlama"
```

Güncellemek için aynı klasörde `git pull` çalıştırın.

**Otomatik güncelleme (isteğe bağlı).** Skill'in her gün GitHub'daki son sürüme kendiliğinden çekilmesi için bir zamanlanmış görev ekleyin. Görev yalnızca ileri sarılabilen güncellemeleri alır (`--ff-only`); klasördeki kendi değişikliklerinizi ezmez, güncelleme onlarla çakışırsa o günü atlar.

Windows PowerShell'de (her gün 09:00'da; bilgisayar o saatte kapalıysa açıldığında çalışır):

```powershell
$a = New-ScheduledTaskAction -Execute "git" -Argument "-C `"$HOME\.claude\skills\bist-hisse-puanlama`" pull --ff-only"
$t = New-ScheduledTaskTrigger -Daily -At 9am
$s = New-ScheduledTaskSettingsSet -StartWhenAvailable
Register-ScheduledTask -TaskName "bist-hisse-puanlama guncelleme" -Action $a -Trigger $t -Settings $s
```

Kaldırmak için: `Unregister-ScheduledTask -TaskName "bist-hisse-puanlama guncelleme"`.

macOS ve Linux'ta (cron, her gün 09:00):

```bash
(crontab -l 2>/dev/null; echo '0 9 * * * git -C "$HOME/.claude/skills/bist-hisse-puanlama" pull --ff-only') | crontab -
```

**Repoyu zaten başka bir klasöre klonladıysanız** (ör. katkı vermek için), ikinci bir kopya yerine skill klasörünü o klona bağlayın. Böylece klonda yaptığınız her değişiklik ve her `git pull`, bir sonraki oturumda Claude Code'a kendiliğinden yansır:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\bist-hisse-puanlama" -Target "C:\klonun\yolu\bist-hisse-puanlama"
```

```bash
ln -s /klonun/yolu/bist-hisse-puanlama ~/.claude/skills/bist-hisse-puanlama
```

Bağlantıyı silmek klonu silmez: `Remove-Item "$HOME\.claude\skills\bist-hisse-puanlama"` (Windows) ya da `rm ~/.claude/skills/bist-hisse-puanlama` (macOS, Linux).

Skill'i Claude uygulamasına ZIP olarak da yüklediyseniz Claude Code'da aynı adlı iki skill görünür ve eski sürüm seçilebilir. Claude Code'da yalnızca bu kurulumu kullanmak için yüklenen kopyayı **Ayarlar → Eklentiler** sayfasından kaldırın. Yüklenen kopya GitHub'dan güncellenmez; her yeni sürümde ZIP'in yeniden yüklenmesi gerekir.

## Kullanım

Claude'a şirketi hisse koduyla ya da adıyla yazmanız yeterli. Örnek istekler:

| İstek | Ne alırsınız |
|---|---|
| `THYAO'yu puanla` | 9 kriterli puan tablosu, bant, riskler, kaynaklar ve 2–3 cümlelik sade özet |
| `Türk Hava Yolları şu an alım fırsatı mı?` | Aynı rapor; skill "alım fırsatı" sorusuna al/sat demeden puan ve bantla cevap verir |
| `ASELS, TUPRS ve BIMAS'ı puanla, puana göre sırala` | Her şirket için ayrı rapor ve sonunda sıralı özet tablo |
| `KCHOL'u puanla, holding iskontosunu da göster` | Holdinglerde solo net nakit ve net aktif değer iskontosu bilgi olarak eklenir |
| `Bu raporu kart olarak da hazırla` | Rapordan sonra: aynı bilgilerle tek sayfalık, paylaşılabilir rapor kartı |
| `EREGL'in puanında hangi kalemler sınırda?` | Rapordan sonra: eşiğe yakın kalemler ve bandın değişip değişmeyeceği |

Bir analiz yaklaşık 5 dakika, isteğe bağlı rapor kartı yaklaşık 2 dakika sürer (bkz. Bilinen sınırlamalar).

### Puanlama betiğini tek başına kullanmak

Puanlama mantığı Claude'dan bağımsız da çalışır. Verileri kendiniz toplayıp betiği çalıştırabilirsiniz:

```bash
python3 scripts/puanla.py examples/test-14-hisse-v3.2.json
```

`scripts/puanla.py`, `SKILL.md` dosyasının sonundaki betiğin birebir kopyasıdır. Girdi alanları `SKILL.md` içinde açıklanmıştır.

## Bilinen sınırlamalar

- **Bu bir değer taramasıdır.** Skill "şirket ucuz ve sağlam mı" sorusunu cevaplar, "büyüme bugünkü fiyatı hak ediyor mu" sorusunu cevaplamaz. Sipariş birikimi veya büyüme beklentisi kriterlere girmez; piyasa tarafından yeniden fiyatlanmış büyüme şirketleri (ör. ASELS) değerleme kalemlerinden puan alamaz.
- Yoğun yatırım dönemindeki şirketlerde serbest nakit akışı negatif çıkabilir. Rapor bu durumda bakım yatırımı varsayımıyla hesaplanan SNA verimini bilgi olarak gösterir, ama puana katmaz.
- Tarihsel çarpan verileri birçok sitede ücretli üyelik arkasındadır; skill açık kaynaklardaki yıl sonu değerleriyle çalışır.
- Holdinglerde net aktif değer iskontosu puana girmez; tutarlı bir tarihsel ortalama bulunamadığı için yalnızca bilgi olarak gösterilir.
- Sektör medyanları veri sağlayıcının sektör sınıflandırmasına bağlıdır. BIST'te doğrudan rakibi olmayan şirketlerde (ör. Tüpraş, Aselsan) sektör kıyası kabadır.
- Piotroski testleri, özgün yönteme uygun olarak son iki tam mali yıl üzerinden yapılır; bu yüzden yıl içindeki en son gelişmeleri yansıtmaz.
- Mali tablo servisi İş Yatırım'ın sitesine bağlıdır; site yapısı değişirse `SKILL.md` içindeki JavaScript parçasının güncellenmesi gerekebilir.
- Bazı sektörlerde (ör. vadeli alımla çalışan perakende) sitelerin FAVÖK tanımları birbirinden çok farklı olabilir; skill bu durumda sektör kıyasını atlar, bu da puanı daha az kaleme dayandırır.
- Fintables rakip analizi sayfası tarayıcı gerektirir; tarayıcı aracı olmayan kullanıcılarda sektör verisi eksik kalabilir. Bu durumda sektör kalemleri hariç tutulur ve puan daha az kaleme dayanır.
- Bir hisse analizi kısa bir soru-cevaptan çok daha uzun sürer ve daha çok kullanım harcar, çünkü skill her şirkette onlarca sayfa ve tablo okur. Testte (SISE, Kasım 2026) analiz yaklaşık 5 dakika, rapor kartı yaklaşık 2 dakika sürdü ve kullanım limitinin yaklaşık %5'ini harcadı; oran planınıza göre değişir. Aynı anda çok sayıda şirket istemek limiti zorlayabilir.
- `examples/eski-2x/` altındaki şirket raporları 2.x sürümleriyle üretildi ve v3.2 puanlarıyla tutmaz (ör. THYAO 2.x'te 55, v3.2'de 41). Fark betikten değil, v3.x'te değişen veri toplama kurallarından gelir. Güncel puanlar için `examples/test-14-hisse-v3.2.json` dosyasını betikle çalıştırın.

## Katkı

Eşikler gerçek şirket analizleriyle ayarlanmıştır ve geliştirilmeye açıktır. Önerilerinizi issue veya pull request olarak gönderebilirsiniz. Eşik değiştiren bir öneride lütfen birkaç şirketin eski ve yeni puanını karşılaştırın.

## Lisans

[MIT](LICENSE)

## Uyarı

Bu proje eğitim ve kişisel analiz amaçlıdır. Üretilen puanlar yatırım tavsiyesi değildir; yatırım danışmanlığı hizmeti yalnızca yetkili kuruluşlarca verilebilir. Veriler üçüncü taraf kaynaklardan alınır ve hatalı, eksik ya da gecikmeli olabilir.


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
