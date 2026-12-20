# Etkileşimli 3D Avatar Chatbot (Orijinal Model)

Konuşma tabanlı duygu analizi (DistilBERT), yerel LLM (Ollama / llama3.1:8b), RAG ve gerçek zamanlı dudak senkronizasyonu (Wav2Vec2 + Three.js/VRM) özelliklerine sahip 3D avatar chatbot projesi.

## Gereksinimler
- **Python 3.10+** (Python 3.10 – 3.12 önerilir)
- [Ollama](https://ollama.com/)

## Kurulum ve Çalıştırma
1. Gerekli Python kütüphanelerini yükleyin:
```bash
pip install -r requirements.txt
```
2. **Yerel Dil Modelini (Ollama) Başlatın:**
```bash
ollama pull llama3.1:8b
ollama serve
```
3. **Model Ağırlıklarını İndirin:** Büyük model ağırlıkları [Releases (v1.0)](https://github.com/dilaracb/avatar-chatbot/releases/tag/v1.0) bölümünde paylaşılmıştır:
   - `wav2vec2_viseme_model.pt` -> `models/` klasörüne yerleştirin.
   - `model.safetensors` -> `models/emotion_distilbert/` klasörüne yerleştirin.
4. Sunucuyu başlatın:
```bash
uvicorn main:app --reload --port 8000
```
5. Tarayıcıda `http://127.0.0.1:8000` adresini açın.
