# TASKFLOW – Görev Yönetim Sistemi

TASKFLOW, kullanıcıların görevlerini oluşturmasına, listelemesine, güncellemesine ve silmesine olanak sağlayan web tabanlı bir görev yönetim uygulamasıdır.

## Kullanılan Teknolojiler

### Frontend
- React 19
- Vite
- JavaScript
- CSS

### Backend
- Node.js
- Express.js
- CORS

## Projeyi Bilgisayara İndirme

Projeyi bilgisayarınıza indirmek için öncelikle Git ve Node.js programlarının kurulu olması gerekir.

### 1. GitHub Üzerinden İndirme

1. TASKFLOW GitHub sayfasını açın.
2. Code butonuna tıklayın.
3. Download ZIP seçeneğini seçin.
4. İndirilen ZIP dosyasını bilgisayarınıza çıkarın.

Proje bağlantısı:

https://github.com/Sudecklccc/TASKFLOW

### 2. Terminal Üzerinden İndirme

Projeyi terminal kullanarak indirmek için aşağıdaki komutları çalıştırın:

```bash
git clone https://github.com/Sudecklccc/TASKFLOW.git
cd TASKFLOW
```

## Kurulum ve Çalıştırma

Projenin backend ve frontend bölümleri ayrı terminallerde çalıştırılmalıdır.

### 1. Backend Kurulumu

Projenin ana klasöründe terminal açın.

Gerekli paketleri yükleyin:

```bash
npm install
```

Backend sunucusunu başlatın:

```bash
node index.js
```

Backend sunucusu aşağıdaki adreste çalışır:

http://localhost:3000

Sunucunun çalıştığını kontrol etmek için bu adresi tarayıcıda açabilirsiniz.

### 2. Frontend Kurulumu

Yeni bir terminal açın ve frontend klasörüne geçin:

```bash
cd frontend
```

Gerekli paketleri yükleyin:

```bash
npm install
```

Frontend uygulamasını başlatın:

```bash
npm run dev
```

Vite tarafından verilen yerel bağlantı üzerinden uygulamaya erişebilirsiniz. Varsayılan adres:

http://localhost:5173

## API Bilgileri

Backend API adresi:

http://localhost:3000/api/tasks

Görev işlemleri için aşağıdaki HTTP metotları desteklenmektedir:

- GET: Görevleri listeleme
- POST: Yeni görev oluşturma
- PUT: Görev güncelleme
- DELETE: Görev silme

## Proje Özellikleri

- Görev ekleme
- Görevleri listeleme
- Görevleri güncelleme
- Görevleri silme
- Frontend ve backend arasında API iletişimi

## Geliştirici

Sude Çakılcı
