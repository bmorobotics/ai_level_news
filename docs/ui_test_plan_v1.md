# UI Test Planı — AI Level News v0.1

**Tarih:** ___________  
**Test Eden:** ___________  
**APK:** app-release.apk (arm64)  
**Backend IP:** ___________:8001

---

## Önce Hazırlık

- [ ] Docker Desktop açık, container'lar çalışıyor
- [ ] Backend: `GET http://<IP>:8001/api/v1/feed` → 200 veya 401 dönüyor (500 değil)
- [ ] APK cihaza yüklendi
- [ ] Test için ayrı bir email hazır (gerçek email kullanma)

---

## BLOK 1 — API Konfigürasyon

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T01 | Uygulamayı ilk kez aç | API Config ekranı gelir (login değil) | ☐ ✅ ☐ ❌ | |
| T02 | IP alanı varsayılan değeri | `192.168.1.` yazıyor, port `8001` | ☐ ✅ ☐ ❌ | |
| T03 | IP yazarken alt önizleme | `http://192.168.x.x:8001/api/v1` canlı güncellenir | ☐ ✅ ☐ ❌ | |
| T04 | Geçerli IP gir → Bağlan | Onboarding ekranına geçer | ☐ ✅ ☐ ❌ | |
| T05 | Uygulamayı kapat → tekrar aç | API Config ekranı **çıkmamalı** | ☐ ✅ ☐ ❌ | |

---

## BLOK 2 — Onboarding

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T06 | Slaytlar arası kaydırma | 3 slayt, nokta indikatörü güncellenir | ☐ ✅ ☐ ❌ | |
| T07 | Son slayt butonu | "Get Started" yazıyor (öncekiler "Next") | ☐ ✅ ☐ ❌ | |
| T08 | "Already have an account?" linki | Login ekranına gider | ☐ ✅ ☐ ❌ | |
| T09 | "Get Started" → Login | Login ekranı açılır | ☐ ✅ ☐ ❌ | |

---

## BLOK 3 — Kayıt (Email)

### T10 — Form Validasyonları

| # | Senaryo | Beklenen Hata | Sonuç | Not |
|---|---------|---------------|-------|-----|
| T10a | Ad boş → Devam Et | "Ad soyad girin" | ☐ ✅ ☐ ❌ | |
| T10b | Email geçersiz (`abc`) → Devam Et | "Geçerli bir e-posta girin" | ☐ ✅ ☐ ❌ | |
| T10c | Şifre 5 karakter → Devam Et | "En az 6 karakter olmalı" | ☐ ✅ ☐ ❌ | |
| T10d | Şifre tekrar farklı → Devam Et | "Şifreler eşleşmiyor" | ☐ ✅ ☐ ❌ | |
| T10e | Şifre göz ikonu → şifre görünür | Karakterler görünür hale gelir | ☐ ✅ ☐ ❌ | |

### T11 — Kayıt Akışı (tam akış)

| # | Adım | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T11a | Geçerli form → Devam Et | Level seçim ekranı açılır | ☐ ✅ ☐ ❌ | |
| T11b | Seviye seç (B1) | Kart vurgulanır (border/renk) | ☐ ✅ ☐ ❌ | |
| T11c | Devam Et → İlgi seçimi | Konu chip'leri görünür | ☐ ✅ ☐ ❌ | |
| T11d | Hiç konu seçmeden Devam Et | Buton pasif (tıklanamaz) | ☐ ✅ ☐ ❌ | |
| T11e | 1 konu seç | Buton aktif hale gelir | ☐ ✅ ☐ ❌ | |
| T11f | Devam Et → Okuma hedefi | 4 seçenek görünür | ☐ ✅ ☐ ❌ | |
| T11g | Hedef seç → Başlayalım | Home Feed açılır | ☐ ✅ ☐ ❌ | |
| T11h | Feed'de haber var mı? | En az 1 haber kartı görünür | ☐ ✅ ☐ ❌ | Kaç haber: ___ |

### T12 — Aynı Email Tekrar Kayıt

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T12 | Kayıtlı email ile tekrar kayıt ol | Hata mesajı çıkar | ☐ ✅ ☐ ❌ | Mesaj: |

---

## BLOK 4 — Giriş (Email)

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T13 | Login → "E-posta ile giriş yap" | Email login ekranı açılır | ☐ ✅ ☐ ❌ | |
| T14 | Doğru email + şifre → Giriş Yap | Home Feed açılır | ☐ ✅ ☐ ❌ | |
| T15 | Yanlış şifre → Giriş Yap | "E-posta veya şifre hatalı" | ☐ ✅ ☐ ❌ | |
| T16 | Şifremi unuttum → email gir → Gönder | Başarı mesajı çıkar | ☐ ✅ ☐ ❌ | |
| T17 | Şifre göster/gizle ikonu | Çalışıyor | ☐ ✅ ☐ ❌ | |

---

## BLOK 5 — Google Giriş

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T18 | "Google ile devam et" butonuna bas | Loading spinner görünür | ☐ ✅ ☐ ❌ | |
| T19 | Google yapılandırılmamışsa | Hata mesajı çıkar (crash değil) | ☐ ✅ ☐ ❌ | Mesaj: |

---

## BLOK 6 — Biyometrik

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T20 | Settings'te biyometrik toggle görünüyor mu? | Cihazda var → görünür, yoksa → gizli | ☐ ✅ ☐ ❌ | |
| T21 | Toggle aç → cihaz doğrulama | Parmak izi / PIN sorulur | ☐ ✅ ☐ ❌ | |
| T22 | Toggle açıkken uygulamayı kapat → aç | Biyometrik ekranı gelir | ☐ ✅ ☐ ❌ | |
| T23 | Biyometrik başarısız (iptal et) | Login ekranına yönlendirir | ☐ ✅ ☐ ❌ | |

---

## BLOK 7 — Ana Feed

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T24 | Feed yüklenirken | Loading indicator görünür | ☐ ✅ ☐ ❌ | |
| T25 | Haber kartları | Başlık + seviye badge + kaynak görünür | ☐ ✅ ☐ ❌ | |
| T26 | Karta tıkla | Makale detay açılır | ☐ ✅ ☐ ❌ | |
| T27 | Aşağı kaydırma (scroll) | Daha fazla haber yüklenir | ☐ ✅ ☐ ❌ | |

---

## BLOK 8 — Makale Detay

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T28 | Makale içeriği görünüyor | Başlık + body metni var | ☐ ✅ ☐ ❌ | |
| T29 | Seviye butonları (A1-C1) görünür | 5 buton sıralanmış | ☐ ✅ ☐ ❌ | |
| T30 | Hazır seviyeye tıkla (B1) | İçerik değişir | ☐ ✅ ☐ ❌ | |
| T31 | Hazır olmayan seviyeye tıkla | Spinner döner | ☐ ✅ ☐ ❌ | Hangi seviyeler hazır: |
| T32 | Geri butonu | Feed'e döner | ☐ ✅ ☐ ❌ | |

---

## BLOK 9 — Ayarlar

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T33 | Settings ekranına ulaş | Menü öğeleri listelenir | ☐ ✅ ☐ ❌ | Nasıl ulaştın: |
| T34 | Şifre değiştir → yanlış mevcut şifre | Hata mesajı | ☐ ✅ ☐ ❌ | |
| T35 | Şifre değiştir → doğru bilgiler | "Şifre güncellendi" snackbar | ☐ ✅ ☐ ❌ | |
| T36 | İlgi alanları düzenle | Mevcut seçimler işaretli gelir | ☐ ✅ ☐ ❌ | |
| T37 | Günlük hedef değiştir | Kaydet sonrası geri döner | ☐ ✅ ☐ ❌ | |
| T38 | Bildirim saati → aç → saat seç → kaydet | Başarı mesajı | ☐ ✅ ☐ ❌ | |
| T39 | Tüm cihazlardan çıkış → Dialog → Devam | Login ekranına döner | ☐ ✅ ☐ ❌ | |
| T40 | API bağlantı ayarları | API Config ekranı açılır | ☐ ✅ ☐ ❌ | |
| T41 | Çıkış yap | Login ekranına döner | ☐ ✅ ☐ ❌ | |
| T42 | Hesabı sil → Dialog → Devam Et | Login ekranına döner, tekrar giriş yapılamaz | ☐ ✅ ☐ ❌ | |

---

## BLOK 10 — Edge Cases

| # | Test | Beklenen | Sonuç | Not |
|---|------|----------|-------|-----|
| T43 | WiFi kapalıyken uygulama aç | Crash yok, hata mesajı var | ☐ ✅ ☐ ❌ | Ne oldu: |
| T44 | "Giriş Yap" butonuna hızlı 2x tıkla | Tek istek gider, buton disable olur | ☐ ✅ ☐ ❌ | |
| T45 | Kayıt akışında geri butonu (Register adımı) | Bir önceki ekrana döner | ☐ ✅ ☐ ❌ | |
| T46 | Kayıt akışında geri butonu (Level adımı) | Register ekranına döner | ☐ ✅ ☐ ❌ | |
| T47 | Kayıt akışında geri butonu (İlgi adımı) | Level ekranına döner | ☐ ✅ ☐ ❌ | |
| T48 | Kayıt akışında geri butonu (Hedef adımı) | İlgi ekranına döner | ☐ ✅ ☐ ❌ | |
| T49 | Uzun makale scrollu | Takılma / kasma yok | ☐ ✅ ☐ ❌ | |
| T50 | Uygulama arka plana alıp geri gel | State korunur | ☐ ✅ ☐ ❌ | |

---

## Genel Gözlemler

**Crash olan ekranlar:**
```
(varsa ekran adı + hata mesajı)
```

**Yavaş/kasılan yerler:**
```

```

**Beklenmedik davranışlar:**
```

```

**Eksik görünen özellikler:**
```

```

---

## Özet Skoru

| Blok | Toplam | ✅ Geçti | ❌ Kaldı |
|------|--------|---------|---------|
| Blok 1 — API Config | 5 | | |
| Blok 2 — Onboarding | 4 | | |
| Blok 3 — Kayıt | 13 | | |
| Blok 4 — Giriş | 5 | | |
| Blok 5 — Google | 2 | | |
| Blok 6 — Biyometrik | 4 | | |
| Blok 7 — Feed | 4 | | |
| Blok 8 — Makale | 5 | | |
| Blok 9 — Ayarlar | 10 | | |
| Blok 10 — Edge Cases | 8 | | |
| **Toplam** | **60** | | |
