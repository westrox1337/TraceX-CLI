# TraceX CLI

Kodunu tarar, güvenlik ve kalite sorunlarını `dosya:satır` olarak listeler.
Kodu çalıştırmaz, sadece okur.

## Sıfırdan çalıştırma

1. **Node.js 22 veya üstünü kur:** https://nodejs.org adresinden "LTS" sürümünü indir ve kur.
   Kontrol: terminalde `node --version` yaz, `v22` ya da daha büyük bir sayı görmelisin.
2. **Bu repoyu indir:** sayfanın üstündeki yeşil **Code** düğmesi → **Download ZIP**, sonra ZIP'i bir klasöre çıkar.
   Git kullanıyorsan: `git clone https://github.com/westrox1337/TraceX-CLI.git`
3. **O klasörde bir terminal aç:**
   - Windows: klasörü aç, adres çubuğuna `cmd` yaz, Enter.
   - macOS / Linux: terminalde `cd` ile klasöre git.
4. **Taramak istediğin projeyi ver:**

   ```sh
   node cli.js scan C:\Users\sen\projem      # Windows
   node cli.js scan ~/projem                 # macOS / Linux
   ```

Başka bir şey kurman gerekmez.

## Kullanım

```sh
node cli.js scan <klasör>                    # bulguları listeler
node cli.js scan <klasör> --format json      # JSON çıktı
node cli.js scan <klasör> --format sarif     # GitHub Code Scanning için
node cli.js scan <klasör> --sca              # bağımlılık açıklarını da arar (api.osv.dev'e sorar)
node cli.js scan <klasör> --fail-on medium   # hangi seviyede hata kodu verileceği
node cli.js --help                           # tüm seçenekler
```

macOS / Linux'ta kılavuz sayfası: `man ./tracex.1`

## Çıkış kodu

- `0`: eşiği aşan bulgu yok
- `1`: eşiği aşan bulgu var
- `2`: hatalı komut ya da tarama hatası

## Dosyalar

- `cli.js`: programın kendisi
- `tracex.1`: Linux/macOS man sayfası
