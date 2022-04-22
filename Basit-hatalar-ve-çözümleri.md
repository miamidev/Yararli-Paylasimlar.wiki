Basit hatalar ve çözümleri belirtilmiştir. (Alıntıdır.)

> name of undefined:

Hepimizin artık ulan bunu da soruyorsunuz dediği bir hata bu 😠 
Çözüm basit aslında; kaynağı bulmak.

**Kaynaklar:**
- Eklenen bir komutun içi boş,
- Eklenen komutta name kısmı yok.

Dikkat! Sadece "name" olarak değerlendirmeyin. Diğer taglarda hata verirse mutlaka bunla aynı nedendir.
parantez hatası

Yani genelde konsolda } olarak tabir edilen hataya herkes aman koda } ekle geçer diyorda babanın kahvesine mi ekliyorsun 🤨 

Onuda şöyle çözeriz en üstten tek tek pazantezlere tıklayarak kontrol edin. İlla bir parantez gösterilmeyecektir, alttan üste gidin, aynı gösteren parantezi bulmanız yeterli. Eğer gösterilmiyorsa evet direk } koymamız yeterli. Gösteriyorsa } koyunca hata veriyorsa bu sefer ) parantezi illaki konulmalı yani buradaki mesele sizin doğru kapatma yapmanızdır.

> token invalid:

Bunu bilmeyenler maalesef var ama çok basit TOKEN YOK NEYLE BAŞLAYACAK BOT eğer token giriyorsanız, ve aynı hatayı veriyorsa tokeni değiştirip koyun. Yine hata veriyorsa başka bir app(bot projesi) ile deneyin. Onda da çalışmıyorsa kodu kontrol etmekte fayda var. Eğer çalışırsa botunuz ya müşrade altında yakında açılış yada ban yedi geçmiş olsun.

> db.get hatası:

Evet maalesef bu hatayı hayla atanlar var ancak .get yerine .fetch yazarsanız düzelir. Hiç bir şey değişmez.

> module of undefined 

Her bu hatayı görünce lan bu modül kurulu değil mi diyip kurmaya çalışmayın öyle olmuyor npm paketi olan modüllerde geçerli. Ancak npm i hatayı çıkaran modülün adı şeklinde kurarsınız (glitch kullanıcıları npm yerine pnpm yazın) eğer modülsel hata veriyorsa ki genelde db ve canvas oluyor.