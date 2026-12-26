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
| Dağılım ve varsayımlar | Shapiro-Wilk, Lilliefors (KS), Jarque-Bera, Anderson-Darling, White, Breusch-Pagan, Durbin-Watson, Breusch-Godfrey, Ljung-Box, Q-Q grafiği |

**Veri girişi:** Excel (.xlsx/.xls), CSV ya da doğrudan yapıştırılan tablo. Sayısal ve kategorik sütunlar ayrılır; kategorik sütunlar grup karşılaştırmalarında, ki-kare testinde ve regresyonda (kukla değişken) kullanılır.
Türkçe ondalık virgül desteklenir. Uygulamadaki örnek veri seçeneği yapay bir veri seti açar.

**Raporlanan ek çıktılar:** Cohen d / dz, η², ε², Cramér V, Welch ANOVA ve Holm düzeltmeli ikili karşılaştırmalar; OLS'de HC3 ve artık tanıları; lojistikte odds oranı ve AUC; Ridge/Lasso'da çapraz doğrulamayla λ.

## Dosyalar

- `statistics_app.py` — uygulama
- `veri.py` — veri yükleme, sütun rolleri, eksik değer
- `ortak.py` — örnek veri ve alt bilgi

## Yerelde çalıştırma

    pip install -r requirements.txt
    streamlit run statistics_app.py

Sitede yayınlanan sürüm `msabridogruyol.github.io` deposundaki `araclar/istatistik-analiz-paketi/app/` klasöründedir; bu depo onunla aynı tutulur.

© Mustafa Sabri Doğruyol · https://msabridogruyol.com
