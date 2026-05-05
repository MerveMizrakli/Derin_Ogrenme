Corn Disease Prediction with Deep Learning

Projenin Temel Amacı
Tarım sektörü, küresel gıda güvenliğinin temel taşıdır; ancak bitki hastalıkları her yıl ciddi ürün kayıplarına yol açmaktadır. Bu projenin temel amacı, mısır bitkisinde sık görülen hastalıkları yapay zeka ve derin öğrenme teknikleriyle hızlı ve doğru bir şekilde tespit etmektir. 

Geleneksel yöntemlerle hastalık teşhisi uzmanlık ve zaman gerektirirken, bu model sayesinde çiftçiler ve tarım uzmanları sadece bir fotoğraf yükleyerek hastalık teşhisini saniyeler içinde gerçekleştirebilir. Bu dijital dönüşüm, erken müdahale şansını artırarak ilaçlama maliyetlerini düşürmeyi ve verimliliği maksimize etmeyi hedefler.
Proje Özeti
Bu çalışma, bilgisayarlı görü (Computer Vision) tekniklerini kullanarak mısır yapraklarını analiz eden uçtan uca bir sınıflandırma uygulamasıdır.

*   **Mimari:** Projede, görüntü tanıma alanında başarısı kanıtlanmış olan VGG16 (Visual Geometry Group) modeli kullanılmıştır.
*   **Yöntem:** Transfer Learning (Transfer Öğrenme) yaklaşımı tercih edilerek, devasa veri setlerinde eğitilmiş ağırlıklar mısır hastalıkları veri setine uyarlanmıştır (Fine-tuning).
*   **Veri Seti:** Model; Blight (Yanıklık), Common Rust (Pas), Gray Leaf Spot (Gri Leke) ve Healthy (Sağlıklı) olmak üzere 4 farklı sınıfı ayırt edebilmektedir.
*   **Teknoloji Yığını:** Model eğitimi TensorFlow/Keras ile gerçekleştirilmiş, kullanıcı arayüzü ise gerçek zamanlı test imkanı sunan Streamlit ile web tabanlı hale getirilmiştir.

## 📂 Dosya Yapısı
*   `bitki_hastalik_modeli.h5`: Eğitilmiş model ağırlıkları.
*   `app.py`: Streamlit web arayüzü ve tahminleme mantığı.
*   `Corn_Disease_Prediction.ipynb`: Modelin eğitim adımlarını içeren notebook.

## 🛠️ Kurulum ve Çalıştırma

1.  **Depoyu Klonlayın:**
    ```bash
    git clone [https://github.com/MerveMizrakli/Derin_Ogrenme.git](https://github.com/MerveMizrakli/Derin_Ogrenme.git)
    cd Derin_Ogrenme

    pip install tensorflow streamlit numpy pillow
    streamlit run app.py
    Geliştiren: Merve Mızraklı
