# Değişiklik günlüğü

## v2.4 · Aralık 2026

- **Şehirler arası fiyat karşılaştırma:** pazar tablosunda her malın yanındaki grafik düğmesi, o malın 7 şehirdeki alış/satış fiyatını (satışa göre sıralı, bulunduğun şehir vurgulu) ve açık şehrin son günlerdeki fiyat çizgisini gösterir. Yalnızca ham fiyat; rota önerisi yok. Kervan olmasa da çalışır.
- **Son durağa dön:** kervan bir şehirdeyken kervan panelinde, geldiği şehre tek dokunuşla dönüş düğmesi (süre gösterilir; otomatik yürütme yok).
- Yalnızca arayüz katmanıdır; simülasyon, puanlama, bulmaca üretimi ve kayıt anahtarları değişmedi, yeni kayıt anahtarı yok.

## v2.3 · Aralık 2026

- **Başarımlar ve Rekorlar:** başlık ekranındaki ve duraklatma menüsündeki yeni pencere; 10 başarım (ilk kâr, büyük vurgun, seri tüccar, han sahibi, zincir han, sözleşme, haydut, filo, 5.000 akçe, doğru söylenti), kişisel rekorlar ve bu seferin istatistikleri. Başarım açılınca bildirim çıkar. Kayıt: `arena.kervan.ach.v1`.
- **Kâr serisi:** art arda kârlı satışlarda (3, 5, 8, 12) bildirim ve «en kârlı tek satış» rekoru bildirimi. Seri yalnız oturumda tutulur; en uzun seri rekor olarak saklanır.
- Yalnızca arayüz katmanıdır; simülasyon, puanlama, bulmaca üretimi ve mevcut kayıt anahtarları değişmedi. `?auto` ve `?nosave` kalıcı yazmaz.

## v2.2 · Aralık 2026

- **Zafer kaydı:** zafer ekranından «Ana menü»ye dönüp «Devam et» dersen oyun artık donuk harita yerine Sonsuz modda devam eder.
- **Paneller:** pazar/han/kervan paneli yenilenirken (gün değişimi, alım-satım, varış) kaydırma konumun korunur; ticaret kaydırıcısı iptal edilen dokunuşta takılı kalmaz.
- **Kervan paneli:** yolda yön değiştirince rota satırındaki çıkış şehri doğru gösterilir.
- **Dokunmatik:** panellerde dikey parmak kaydırma açıldı; hızlı ticaret düğmeleri 44 piksel oldu.
- **Erişilebilirlik:** «hareketi azalt» ayarı oyunun duraklama/sarsıntı efektlerine de uygulanır.
- **Dil:** şehir panelindeki «fark %», duraklatmadaki klavye kısayolları ve sürüm etiketi (v2.2 · Aralık 2026) seçili dile uyar.
- **Başlık ekranı:** harita şehir etiketleri oyun başlayana kadar gizli.
- **Hata dayanıklılığı:** yüklenemeyen 3D görseller kırık simge yerine çizili SVG simgeye (mallar) döner ya da gizlenir; `?noassets` malları çizili simgelerle gösterir.
- **Performans:** düşük kalitede üst bulanıklık katmanı (`#dof`) kapanır.
- **Diğer:** `?nosave` artık ayarları, en iyi skoru ve sefer kaydını da yazmaz; portal yapılarında bitiş ekranındaki «Başka bir oyun» bağlantısı gizlenir.
- Kayıt anahtarları ve oyun dengesi değişmedi.

## v2.1 · Kasım 2026

- **Yenilikler penceresi:** başlık ekranında sürüm etiketi (v2.1 · Kasım 2026); tıklayınca bu güncellemenin maddeleri açılır (Türkçe ve İngilizce).
- **Son seferler ve rozetler:** bitirdiğin son 8 seferin sonucu (zafer / iflas / süre doldu, gün, yıldız, puan) yerelde, `arena.kervan.history` anahtarında tutulur. Rozetler: «İlk zafer», «Hızlı kervan» (180. günden önce zafer), «Üç yıldız», «Beş sefer». Mevcut `save`, `best` ve `settings` anahtarlarına dokunulmadı; eski kayıtla açılış çalışıyor. «Hızlı kervan» ayrıca ortak rozet sistemine de işlenir (`Arena.award`).
- **Dokunma hedefleri:** dokunmatik ekranda 1x/2x/4x hız düğmeleri 36 pikselden 44 piksele çıktı.
- **Erişilebilirlik:** harita ve panel etiketleri (ekran okuyucu) seçili dile uyuyor; sayfa dili Türkçe iken İngilizce kalıyorlardı.
- **Sayfa:** `<title>`, açıklama, Open Graph ve Twitter kartı Türkçeleştirildi; `canonical`, `og:locale`, simge ve `theme-color` eklendi; Türkçe 404 sayfası eklendi; başlık ekranına «Diğer oyunlar» bağlantısı konuldu (portal yapılarında gizli).
- **Test:** `test/duman.mjs` duman testi eklendi (sayfa açılışı, konsol hatası, oyun başlangıcı, duraklatma, Yenilikler penceresi, telefonda taşma, bot sezonu).

## v2.0 · Kasım 2026

Yeni görsel kimlik ve `arena-core` v2; ayrıntı için README.
