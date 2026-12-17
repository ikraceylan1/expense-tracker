# Harcama takibi

[Uygulamayı tarayıcıda dene](https://ikraceylan1.github.io/expense-tracker/)

Gelir ve giderleri girince bakiye güncelleniyor. İşlem geçmişinde kategoriye veya işlem türüne göre filtreleme yapabilir, giderlerin dağılımını grafikte görebilirsiniz.

Örneğin 1.000 TL gelir ve 150 TL gider ekleyin. Başlangıç bakiyesi sıfırsa kalan tutar 850 TL olmalı. Sayfayı yenilediğinizde iki işlem de listede kalır.

## Bilgisayarda çalıştırma

Depoyu indirin ve `index.html` dosyasını VS Code'da Live Server ile açın. Alternatif olarak Python kuruluysa proje klasöründe aşağıdaki komutu çalıştırın.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

[Yerel uygulamayı açın](http://127.0.0.1:8000). Grafik için Chart.js 4 CDN üzerinden yüklendiğinden internet bağlantısı gerekir.

## Veriler nerede?

[JavaScript kodu](script.js) işlemleri tarayıcının localStorage alanında `transactions` adıyla saklıyor. Demo ve yerel kopya ayrı kayıt tutar. Tarayıcının site verilerini silerseniz işlemler de silinir.

[Sayfa yapısı](index.html) · [Stiller](style.css)
