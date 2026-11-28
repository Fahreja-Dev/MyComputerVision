# MyComputerVision

Panduan Instalasi:
1. Masuk ke directory MyComputerVision, ketik perintah:
```bash
cd MyComputerVision
```

2. Install dependensi framework Django nya, ketik perintah:
```bash
python -m pip install Django==6.1.3
```

3. Install dependensi python-dotenv untuk menyimpan nilai konfigurasi dan secret key yang bersifat tertutup, ketika perintah:
```bash
python -m pip install python-dotenv
```

4. Buat file dengan nama `.env`, lalu dengan nilai:
```dotenv
SECRET_KEY=tempel-secret-key-kamu
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
```

5. Migrasi bawaan Django untuk menyiapkan tabel, ketik perintah:
```bash
python manage.py migrate
```

6. Untuk menjalankan project nya, ketik perintah:
```bash
python manage.py runserver
```