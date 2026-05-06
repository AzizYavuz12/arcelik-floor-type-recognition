Multivariate Time-Series Classification for Floor Type Recognition
Bu proje, bir robot süpürgenin farklı sensörlerinden gelen çok değişkenli zaman serisi verilerini analiz ederek, robotun üzerinde hareket ettiği zemin tipini (fayans, halı, parke vb.) tahmin eden makine öğrenmesi modellerini içermektedir.

📌 Proje Özeti
Robotik sistemlerde zemin algılama, vakum gücü optimizasyonu ve navigasyon stratejileri için kritik bir öneme sahiptir. Bu projede:

Motor RPM, Vakum Basıncı, Voltaj, Akım ve Tekerlek RPM gibi çeşitli sensör verileri işlenmiştir.

Zaman serisi verilerinden anlamlı öznitelikler (features) çıkarılarak sınıflandırma modelleri eğitilmiştir.

Farklı zemin türleri arasındaki karakteristik sinyal değişimleri analiz edilmiştir.

📊 Veri Seti ve Sınıflar
Veri seti, 6 farklı zemin tipi için toplanmış .csv dosyalarından oluşmaktadır:

Tile (Fayans)

Hardwood (Sert Ahşap)

Carpet (Halı)

Laminate (Laminat)

Vinyl (Vinil)

Cork (Mantar)

Her bir örnek, zaman bazlı kaydedilmiş çok sayıda sensör sinyali içermektedir.  

🛠️ Kullanılan Teknolojiler ve Kütüphaneler
Projede Python ekosisteminin güçlü veri bilimi araçları kullanılmıştır:

Veri İşleme: pandas, numpy, scipy

Öznitelik Çıkarımı: tsfresh (Zaman serisi öznitelikleri için)

Görselleştirme: plotly (İnteraktif sinyal analizi ve EDA için)

Makine Öğrenmesi:

scikit-learn (Random Forest, Extra Trees, SVC)

XGBoost & LightGBM

VotingClassifier (Ensemble yaklaşımları için)

🚀 İş Akışı (Pipeline)
Keşifsel Veri Analizi (EDA): Sinyallerin zaman içindeki değişimleri ve zeminler arasındaki farklar görselleştirilmiştir.  

Ön İşleme: Eksik verilerin (NaN) giderilmesi, zaman bazlı gruplama ve normalizasyon işlemleri uygulanmıştır.  

Feature Engineering: Zaman serilerinden istatistiksel ve frekans tabanlı öznitelikler çıkarılmıştır.

Modelleme: Stratified K-Fold çapraz doğrulama ile çeşitli algoritmalar test edilmiş ve hiperparametre optimizasyonu yapılmıştır.  

Değerlendirme: Modeller Accuracy ve F1-Score metrikleri kullanılarak karşılaştırılmıştır.  

📝 Notlar
Bu çalışma, 30 Nisan 2026 tarihinde bir Ar-Ge Datathonu şablonu temel alınarak geliştirilmiştir. Proje dosyası, uçtan uca bir veri bilimi iş akışını takip edecek şekilde yapılandırılmıştır.  

Nasıl Kullanılır?
Depoyu klonlayın:

Bash
git clone https://github.com/AzizYavuz12/arcelik-floor-type-recognition.git
Gerekli kütüphaneleri yükleyin:

Bash
pip install pandas numpy plotly scipy scikit-learn xgboost lightgbm tsfresh
Notebook dosyasını (.ipynb) Jupyter Lab veya Google Colab üzerinden çalıştırın.

Yazar: Aziz Yavuz

Tarih: Mayıs 2026
