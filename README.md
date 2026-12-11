# Student Management System

Go ile geliştirilen RESTful API üzerine inşa edilmiş **Student Management** web arayüzü. Öğrenci kayıtlarını listeleme, ekleme, düzenleme, görüntüleme ve silme (CRUD) işlemlerini modern ve modüler bir Vue.js yapısıyla sunar.

## Özellikler
- **Öğrenci Yönetimi (CRUD):** Yeni öğrenci ekleme (`Create`), mevcut kayıtları güncelleme (`Edit`), detay görüntüleme (`View`) ve silme (`Delete`).
- **Durum Yönetimi (State Management):** Pinia (`studentStore.js`) ile merkezi veri akışı.
- **Sayfa Yönlendirme:** Vue Router ile sayfa geçişleri (`Home`, `About Us`, `Students`).
- **Dağıtıma Hazır Yapı:** `Dockerfile` ve `nginx.conf` ile konteyner ve sunucu ortamlarına uyumlu yapılandırma.

## Kullanılan Teknolojiler
- **Frontend:** Vue.js, Vite, Pinia, Vue Router, JavaScript
- **Backend (Entegre REST API):** Go (RESTful API)
- **Dağıtım & Ortam:** Docker, Nginx, `.env` yapılandırmaları

## Kurulum ve Çalıştırma

1. Depoyu klonla:
   ```bash
   git clone [https://github.com/Livazze/Frontend-in-Vue.js.git](https://github.com/Livazze/Frontend-in-Vue.js.git)
   cd Frontend-in-Vue.js

 * Bağımlılıkları yükle:
   npm install

 * Ortam değişkenlerini ayarla (.env / .env.development):
   Backend API adresini ilgili çevre dosyasında tanımla.
 * Geliştirme sunucusunu başlat:
   npm run dev

 * Üretim (production) çıktısını al:
   npm run build


---

İstersen bu `README.md` metnine Go backend reposunun bağlantısını veya projenin canlı/Docker çalıştırma detaylarını da ekleyebiliriz; şu anki haliyle CV için gayet derli toplu ve okunaklı duruyor.
