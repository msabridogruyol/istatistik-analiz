# İstatistik Analiz Paketi

**Kullanmak için:** https://msabridogruyol.com/araclar/istatistik-analiz-paketi/

Tanımlayıcı istatistikten hipotez testlerine, regresyondan dağılım tanılarına kadar 24 analizi tek arayüzde
çalıştıran ve sonuçları Türkçe yorumlayan araç. Araç doğrudan tarayıcıda çalışır (Pyodide + stlite);
veriler cihazdan çıkmaz, kurulum gerekmez.

| Kategori | Analizler |
|---|---|
| Tanımlayıcı | Özet istatistikler, korelasyon matrisi, kutu grafikleri, histogramlar |
| Hipotez testleri | t-testleri (tek örneklem, Welch, eşleştirilmiş), ANOVA, Kruskal-Wallis, Mann-Whitney U, Wilcoxon, ki-kare, F testi, Levene |
| Regresyon | OLS, WLS, lojistik regresyon, Ridge/Lasso |
| Dağılım ve varsayımlar | Shapiro-Wilk, Kolmogorov-Smirnov, Jarque-Bera, Anderson-Darling, White, Breusch-Pagan, Durbin-Watson, Ljung-Box, Q-Q grafiği |

**Veri biçimi:** Excel (.xlsx) ya da CSV; ilk sütun gözlem numarası, diğer sütunlar sayısal değişkenler.
Türkçe ondalık virgül desteklenir. Uygulamadaki "Örnek veriyle dene" düğmesi yapay bir örnek veri seti açar.

## Yerelde çalıştırma

    pip install -r requirements.txt
    streamlit run statistics_app.py

Sitede yayınlanan sürüm `msabridogruyol.github.io` deposundaki `araclar/istatistik-analiz-paketi/app/` klasöründedir; bu depo onunla aynı tutulur.

© Mustafa Sabri Doğruyol · https://msabridogruyol.com
