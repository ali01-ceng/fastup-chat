Bu proje, backend ve frontend dosyalarını ayrı ayrı çalıştırarak, mikrofondan konuşmayı metne dönüştüren (Speech-to-Text) ve karşılıklı chatleşmeyi sağlayan bir uygulamadır.


1. Backend’i Çalıştırma
---------------------------------------------------------------------------------------------------
Komut istemcisinde backend klasörüne gidin:

cd C:\Users\mm\Desktop\fastup-chat1\fastup-chat\backend (Sizde klasör neredeyse)
----------------------------------------------------------------------------------------------------
Sanal ortamı (venv) aktifleştirin:

.\venv\Scripts\activate

Not: Sanal ortam, bağımlılıkların izole bir şekilde yüklenmesini sağlar. Bu sayede sistem genelindeki Python paketlerinden bağımsız çalışır.
----------------------------------------------------------------------------------------------------
Backend sunucusunu başlatın:

uvicorn main:app --reload --port 4000

Buradaki --port 4000 parametresi, frontend’in backend’e 4000 portu üzerinden bağlanması için gereklidir.
------------------------------------------------------------------------------------------------------
Backend API’yi tarayıcıda test etmek için:

http://127.0.0.1:4000/docs

Buradan FastAPI üzerinden mesajları ve API endpoint’lerini kontrol edebilirsiniz.


2. Frontend’i Çalıştırma
--------------------------------------------------------------------------------------------------------
Komut istemcisinde frontend klasörüne gidin:

cd C:\Users\mm\desktop\fastup-chat1\fastup-chat\frontend\chat-frontend
--------------------------------------------------------------------------------------------------------
Frontend uygulamasını başlatın:

npm start

Bu komut, React tabanlı frontend sayfasını açar ve backend ile iletişim kurarak chat uygulamasını çalıştırır.


3. Kullanım Notları

Kullanılan model İngilizce anlamaya yöneliktir, bu yüzden mesajlaşma ve konuşmaların doğru çalışması için İngilizce kullanılması önerilir.

Backend ve frontend ayrı portlarda çalışır; frontend, backend’e belirttiğiniz port üzerinden bağlanır.

Model bazen anlamsız veya tutarsız cevaplar verebiliyor. Bu, modelin yetenekleriyle ilgili bir durum. Daha güçlü bir model kullanmak için daha iyi sistem ve donanım gerekiyor.