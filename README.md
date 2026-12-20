# Etkileşimli 3D Avatar Chatbot (Orijinal Model)

Konuşma tabanlı duygu analizi, RAG (Retrieval-Augmented Generation) ve gerçek zamanlı dudak senkronizasyonu (lip-sync) özelliklerine sahip 3D VRM avatar chatbot projesi.

## Özellikler
- **3D Avatar & Dudak Senkronizasyonu:** Three.js & `@pixiv/three-vrm` ile gerçek zamanlı viseme (ağız hareketi) ve yüz ifadesi kontrolü.
- **Duygu Analizi:** DistilBERT tabanlı 6 sınıflı yerel duygu sınıflandırması.
- **Yerel LLM & RAG Bilgi Tabanı:** Ollama (`llama3.1:8b`) ve çok dilli embedding (`paraphrase-multilingual-MiniLM-L12-v2`) ile AKÜ dokümanlarından kaynaklı yanıt üretimi.
- **Sesli & Yazılı Sohbet:** Yerel `faster-whisper` (STT), `edge-tts` (TTS) ve Türkçe/İngilizce dil desteği.

## Kurulum ve Çalıştırma
1. Gerekli Python kütüphanelerini yükleyin:
```bash
pip install -r requirements.txt
```
2. **Yerel Dil Modelini (Ollama) Hazırlayın:** [Ollama](https://ollama.com/) kurulu değilse yükleyin ve modeli indirin:
```bash
ollama pull llama3.1:8b
```
3. **Model Ağırlıklarını İndirin:** Büyük model ağırlıkları [Releases (v1.0)](https://github.com/dilaracb/avatar-chatbot/releases/tag/v1.0) bölümünde paylaşılmıştır:
   - `wav2vec2_viseme_model.pt` -> `models/` klasörüne yerleştirin.
   - `model.safetensors` -> `models/emotion_distilbert/` klasörüne yerleştirin.
4. Sunucuyu başlatın:
```bash
uvicorn main:app --reload --port 8000
```
5. Tarayıcıda `http://127.0.0.1:8000` adresini açın.
