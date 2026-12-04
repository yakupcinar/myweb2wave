# Dağıtım — test modu (pre-setup C6)

Tek sunucu, Docker: `web` (Caddy, TLS + statik huni) → `core` (Symfony,
iç ağ :8080) → `db` (Postgres, dışarı kapalı). Ölçümler ve kırma
denemeleri: `docs/decisions/dagitim.md`.

## 1 · Bir kez: sunucu (kullanıcı)

1. Ubuntu 24.04, en az 2 GB RAM; kendi **ssh anahtarınla** (şifre değil).
2. DNS: `API_ALANI`, `HUNI_ALANI` ve `SIP_ALANI` için **A kaydı** → sunucu IP'si.
   Caddy sertifikayı ancak kayıt yayıldıktan sonra alabilir. `SIP_ALANI`
   Web2Sip tarayıcı telefonunun girişi: `/ws` ve `/static/*` host'taki
   Asterisk'e (:8088) gider; Asterisk bu depoda değil, host'a kurulu.
3. Stripe panelinde (**test modu**) Webhooks → uç nokta ekle:
   `https://<API_ALANI>/webhooks/stripe`, olaylar
   `checkout.session.completed`, `customer.subscription.created`,
   `customer.subscription.updated`, `customer.subscription.deleted`,
   `checkout.session.expired` (terk edilen ödemenin IP/UA'sı hemen silinir — Ç59;
   seçilmezse 48 sa cron temizliği yine siler), `invoice.paid` +
   `invoice_payment.paid` (fatura ↔ ziyaret, gelir raporları — M5b) ve
   `charge.refunded` (iadeler — M6a). Liste koddaki olaylarla aynı olmalı:
   `grep -rhoE "'(checkout|customer|invoice|invoice_payment|charge)\.[a-z_.]+'" core/src | sort -u`.
   Verilen `whsec_` → `STRIPE_WEBHOOK_SECRET`.
4. E-posta sağlayıcısı (Ç30): SMTP bilgisi → `MAILER_DSN`. Gönderen alan
   adında SPF/DKIM yoksa kodlar spam'e düşer.

## 2 · Bir kez: hazırlık (root)

```
scp deploy/sunucu-hazirla.sh root@<ip>:
ssh root@<ip> 'bash sunucu-hazirla.sh > /root/hazirla.log 2>&1; echo EXIT=$?'
```

Docker, güvenlik duvarı (22/80/443), `dagitim` kullanıcısı, şifreli ssh ve
root girişi kapalı, depo `/opt/myweb2wave`, günlük yedek (03:15) ve günlük
serbest yanıt temizliği (03:30; 90 günden eski ziyaretler). Bundan
sonra giriş: `ssh dagitim@<ip>`.

## 3 · Değerler (dagitim kullanıcısı)

```
cd /opt/myweb2wave
cp deploy/env.uretim.ornek deploy/.env.uretim && chmod 600 deploy/.env.uretim
```

Doldur; rastgele değerler `openssl rand -hex 32`. Panel şifresinin
**özeti**: `docker compose -f deploy/compose.yaml run --rm core php bin/console security:hash-password`
→ `PANEL_SIFRE_OZETI='…'` (**tek tırnak**, tuzak §26). Panel:
`https://<API_ALANI>/panel`. `UYGULAMA_ANAHTARI_KEEPCHAT`
KeepChat sunucusundakiyle **aynı**. Sırlar sohbete, depoya yazılmaz.

H6 reklam ölçümü isteğe bağlıdır. **Meta** (A30) panelden bağlanır:
Entegrasyonlar › Meta — Pixel ID, CAPI erişim anahtarı, isteğe bağlı test olay
kodu, reklam hesabı ve Insights anahtarı; "Bağlantıyı dene" Meta'ya gerçek
istek atar. Anahtarlar `AYAR_SIFRELEME_ANAHTARI` ile şifreli saklanır — bir kez
üret ve sakla; değişirse anahtarlar panelde yeniden girilir. Ortamda yalnız
`META_GRAPH_API_VERSION` (ör. `vXX.0`). Tarayıcı pikseli Pixel'i sunucudan
alır; imaj yeniden kurulmaz. **TikTok** (A31) da panelden: Entegrasyonlar ›
TikTok — Pixel kodu, Events API anahtarı, isteğe bağlı test olay kodu,
reklamveren kimliği ve Marketing API anahtarı; ortam değişkeni yok. Boş bağlantı
ilgili ağı kapalı tutar. Gerçek trafik öncesinde sağlayıcı panellerinde
test olayını doğrula. Test olay kodları yalnız sunucu olaylarına eklenir.
İzin metni, gizlilik bağlantısı ve geri alma akışı Ç56 kapanmadan ücretli
reklam açılmamalıdır.

Mevcut sunucuya H6b dağıtılırken reklam dönüşüm yeniden-deneme cron'u da
kurulmalıdır. `sunucu-hazirla.sh` bu kaydı tekrar çalıştırıldığında güvenle
yeniler; depoyu güncelledikten sonra root ile sunucuda
`bash /opt/myweb2wave/deploy/sunucu-hazirla.sh` çalıştır. Yeni kurulumlarda
bu cron ilk hazırlıkta zaten eklenir.

## 4 · Her dağıtım

```
cd /opt/myweb2wave && git pull --ff-only
deploy/dagit.sh > /tmp/d.log 2>&1; echo EXIT=$?; tail -5 /tmp/d.log
```

Sıra: ön kontrol (sk_test_, whsec_, sır uzunlukları, null mailer) →
derleme → yedek → göç → servisler → **ölçüm**: `https://<API_ALANI>/health`
sürümü == commit, huni 200. Son satır `DAGITIM TAMAM sürüm=<sha>` değilse
dağıtım olmamıştır.

## Yedek

`/var/backups/myweb2wave/app-*.dump`, 14 gün. Geri yükleme:
`docker exec -i myweb2wave-uretim-db-1 pg_restore -U app -d <boş_db> < dosya`.
⚠️ Yedek aynı diskte (Ç33).

Anket serbest yanıtlarının metni ziyaret tarihinden 90 gün sonra ana DB'den
silinir (`app:huni-metin-cevaplari-sil`). Günlük yedek temizliği nedeniyle
silinen metin, yedeklerde en çok yaklaşık 105 güne kadar kalabilir.
