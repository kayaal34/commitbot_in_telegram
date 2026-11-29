# 🚀 GitHub-Telegram Notification Bot

Bu proje, belirlenen GitHub depolarında (repository) gerçekleşen her **commit** ve **push** olayını anında bir **Telegram Botu** aracılığıyla kullanıcıya bildiren hafif (lightweight) bir Webhook servisidir.

## ✨ Özellikler
* **Anlık Bildirim:** GitHub Webhook'ları sayesinde saniyeler içinde bildirim gönderir.
* **Çoklu Proje Desteği:** Tek bir bot üzerinden sınırsız sayıda depoyu takip edebilir.
* **İmza Doğrulama:** `GITHUB_WEBHOOK_SECRET` tanımlıysa imzası tutmayan istekler 401 ile reddedilir.
* **Güvenli Yapı:** API Token ve Chat ID gibi hassas bilgiler `Environment Variables` (Ortam Değişkenleri) üzerinden yönetilir.
* **Detaylı Mesaj İçeriği:** Bildirim; repo adı, commit mesajı, push yapan kullanıcı ve commit detayına giden doğrudan bağlantıyı içerir.

## 🛠 Kullanılan Teknolojiler
* **Python 3.x**
* **Flask** (Web Framework)
* **Gunicorn** (WSGI HTTP Server)
* **Requests** (HTTP Library)
* **GitHub Webhooks API**
* **Telegram Bot API**

## 🚀 Kurulum ve Dağıtım

### 1. Yerel Kurulum
1. Projeyi klonlayın: `git clone https://github.com/kayaal34/commitbot_in_telegram.git`
2. Gereksinimleri yükleyin: `pip install -r requirements.txt`
3. Ortam değişkenlerini tanımlayın (uygulama `.env` dosyasını otomatik okumaz):
   ```bash
   export TELEGRAM_TOKEN=your_bot_token
   export TELEGRAM_CHAT_ID=your_chat_id
   export GITHUB_WEBHOOK_SECRET=webhook_secret  # GitHub webhook ayarındaki Secret, isteğe bağlı
   ```
4. Çalıştırın: `python app.py` (varsayılan port 10000, `PORT` ile değiştirilebilir) veya `gunicorn app:app`.

### 2. GitHub Webhook Ayarı
Depo ayarlarında **Webhooks > Add webhook** ile şunları girin:
* **Payload URL:** `https://<sunucu-adresiniz>/webhook`
* **Content type:** `application/json`
* **Secret:** `GITHUB_WEBHOOK_SECRET` ile aynı değer (tanımladıysanız)
* **Events:** Just the push event

`GET /` adresi sağlık kontrolü için "Bot ayakta" yanıtı döner.

### 3. Testler
```bash
pip install pytest
python -m pytest -q
```
