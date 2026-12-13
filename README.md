# TraceX CLI

Kodunu tarar, güvenlik ve kalite sorunlarını `dosya:satır` olarak listeler.
Kodu çalıştırmaz, sadece okur. Kurulum gerekmez, Node.js 22+ yeter.

## Çalıştırma

Bu klasörde bir terminal aç:

```sh
node cli.js scan C:\projem                    # bulguları listeler
node cli.js scan C:\projem --format json      # JSON çıktı
node cli.js scan C:\projem --format sarif     # GitHub Code Scanning için
node cli.js scan C:\projem --sca              # bağımlılık açıklarını da arar (api.osv.dev'e sorar)
node cli.js scan C:\projem --fail-on medium   # hangi seviyede hata kodu verileceği
node cli.js --help                            # tüm seçenekler
```

## Çıkış kodu

- `0`: eşiği aşan bulgu yok
- `1`: eşiği aşan bulgu var
- `2`: hatalı komut ya da tarama hatası

## Dosyalar

- `cli.js`: programın kendisi
- `tracex.1`: Linux/macOS man sayfası
