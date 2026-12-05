# Vizyon · Film & Dizi Keşfet

Film ve dizileri keşfetmek, türe göre filtrelemek ve “Ne İzlesem?” sihirbazıyla öneri bulmak için hazırlanmış sade bir web uygulaması. Saf HTML, CSS ve JavaScript ile yazıldı; kurulum, sunucu veya veritabanı gerektirmez. İçerik ve puanlar [TMDB](https://www.themoviedb.org/) API'sinden gelir.

**Canlı site:** https://eylyilmaz.github.io/vizyon/

> Bu, uygulamanın **girişsiz (statik)** sürümüdür. Kullanıcı hesabı, MySQL veritabanı, bölüm takibi ve özel listeler içeren sürüm için: [vizyon-v2](https://github.com/eylyilmaz/vizyon-v2)

## Özellikler

- **Kategoriler:** Popüler Filmler, En Çok Oy Alanlar, Yakında Gelecekler, Popüler Diziler
- **Tür filtresi:** TMDB türlerine ek olarak “Anime” ve “Asya Filmleri / Dizileri” (Güney Kore, Japonya, Çin, Tayland) seçenekleri
- **Arama:** film ve dizilerde birlikte arama
- **Seriler & Evrenler:** Marvel Sinematik Evreni, Star Wars, Orta Dünya, Harry Potter, Hızlı ve Öfkeli, John Wick, Jurassic Park ve daha fazlası. Yapımlar yayın sırasına, bazı serilerde kronolojik sıraya göre listelenir; film/dizi ayrımı yapılabilir.
- **Detay penceresi:** özet, puan, oy sayısı, yayın tarihi, serinin diğer filmleri ve YouTube fragmanı
- **Ne İzlesem?:** film mi dizi mi, tek film mi seri mi, kısa mı uzun dizi mi, hangi türler ve puan tercihi sorularıyla öneri sihirbazı
- **Listem:** ♥ ile eklenen yapımlar tarayıcıda (`localStorage`) saklanır; hesap gerekmez
- **Öne çıkanlar:** üstte kayan büyük tanıtım alanı ve “Daha Fazla Yükle” ile sayfalama

## Kurulum

1. Ücretsiz bir TMDB hesabı açın ve [API ayarları](https://www.themoviedb.org/settings/api) sayfasından **API Anahtarı (v3 auth)** alın. “API Okuma Erişim Belirteci” değil, v3 anahtarı gereklidir.
2. `config.js` dosyasındaki `API_KEY` değerine kendi anahtarınızı yazın:

   ```js
   const API_KEY = "buraya_kendi_anahtarınız";
   ```

3. Uygulamayı açın:
   - `index.html` dosyasını tarayıcıda açabilirsiniz, **veya**
   - bir yerel sunucuyla çalıştırabilirsiniz (ör. VS Code “Live Server” eklentisi ya da `npx serve .`).

## Dosyalar

| Dosya | İçerik |
|---|---|
| `index.html` | Sayfa yapısı, sekmeler ve pencereler (detay, fragman, sihirbaz, hakkında) |
| `style.css` | Koyu tema, kartlar, mobil uyum |
| `app.js` | TMDB istekleri, kategoriler, arama, seriler, Listem ve “Ne İzlesem?” mantığı |
| `config.js` | TMDB API anahtarı |

## Güvenlik notu

Bu sürüm tamamen tarayıcıda çalıştığı için API anahtarı sayfayı açan herkes tarafından görülebilir. Kendi anahtarınızı herkese açık bir depoya göndermeyin. Anahtarın tarayıcıya hiç gönderilmediği, sunucu üzerinden çalışan sürüm için [vizyon-v2](https://github.com/eylyilmaz/vizyon-v2)'ye bakın.

## Teşekkür

Hazırlayan: **Eylül Yılmaz**

Bu ürün TMDB API'sini kullanmaktadır ancak TMDB tarafından onaylanmamış veya sertifikalandırılmamıştır.
