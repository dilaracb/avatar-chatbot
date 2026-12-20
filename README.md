# Etkileşimli 3D Avatar Chatbot (Orijinal Model)

Konuşma tabanlı duygu analizi, RAG (Retrieval-Augmented Generation) ve gerçek zamanlı dudak senkronizasyonu (lip-sync) özelliklerine sahip 3D VRM avatar chatbot projesi.

## Özellikler
- **3D Avatar & Dudak Senkronizasyonu:** Three.js & `@pixiv/three-vrm` ile gerçek zamanlı viseme (ağız hareketi) ve yüz ifadesi kontrolü.
- **Duygu Analizi:** DistilBERT tabanlı metin duygu sınıflandırması.
- **RAG Bilgi Tabanı:** AKÜ akademik takvim ve bölüm dokümanları üzerinden kaynaklı yanıt üretimi.
- **Sesli & Yazılı Sohbet:** Türkçe/İngilizce dil desteği ve eller serbest canlı konuşma modu.

## Kurulum ve Çalıştırma
1. Gerekli kütüphaneleri yükleyin:
```bash
pip install -r requirements.txt
```
2. **Model Ağırlıklarını İndirin:** Büyük model ağırlıkları [Releases (v1.0)](https://github.com/dilaracb/avatar-chatbot/releases/tag/v1.0) bölümünde paylaşılmıştır:
   - `wav2vec2_viseme_model.pt` -> `models/` klasörüne yerleştirin.
   - `model.safetensors` -> `models/emotion_distilbert/` klasörüne yerleştirin.
3. Proje ana dizininde gerekli API anahtarlarını içeren `.env` dosyasını oluşturun.
4. Sunucuyu başlatın:
```bash
uvicorn main:app --reload --port 8000
```
5. Tarayıcıda `http://127.0.0.1:8000` adresini açın.
