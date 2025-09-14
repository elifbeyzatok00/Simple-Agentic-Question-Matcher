# Simple Agentic Question Matcher

## 🎯 Proje Özeti

Fizik ders notlarındaki **11 chunk** ile **50 soru** arasında akıllı eşleştirme yapan basit agentic sistem. Tek Jupyter notebook'ta GPT-4o kullanarak çözüm.

### 📊 Veri
- **Input**: 11 optik ders notu chunk'ı + 50 fizik sorusu
- **Output**: Her chunk'a en uygun 1 soru eşleştir
- **Format**: `<vquestion>question_id</vquestion>` tag'i ekle

## 🚀 Teknoloji Stack

- **🤖 GPT-4o**: Ana reasoning engine
- **📓 Jupyter Notebook**: Tek dosyada tüm kod
- **🐍 Python**: openai, pandas, json

## 📁 Proje Yapısı

```
project/
├── data/
│   ├── sample_lecture_note.json
│   └── sample_questions.json
├── _matcher.ipynb          # 🎯 TEK ANA DOSYA
├── requirements.txt
├── README.md
└── _env/                   # Python virtual environment
```

## 🔧 Kurulum

### 1. Sanal Ortamı Aktifleştir
```bash
# Windows
_env\Scripts\activate

# Linux/Mac
source _env/bin/activate
```

### 2. Bağımlılıkları Yükle
```bash
pip install -r requirements.txt
```

### 3. Jupyter Notebook'u Başlat
```bash
jupyter notebook _matcher.ipynb
```

## 🎮 Kullanım

### Adım 1: API Key Ayarla
`_matcher.ipynb` notebook'unda Cell 4'te:
```python
API_KEY = "your_actual_openai_api_key_here"
```

### Adım 2: Veri Dosyalarını Hazırla
`data/` klasöründe şu dosyaların bulunduğundan emin olun:
- `sample_lecture_note.json`
- `sample_questions.json`

### Adım 3: Notebook'u Çalıştır
1. Tüm cell'leri sırayla çalıştır
2. Son cell'de `main_workflow()` fonksiyonunu çalıştır

## 📊 Çıktılar

### 1. JSON Sonuçlar (`matched_results.json`)
```json
{
  "total_chunks": 11,
  "matched_chunks": 11,
  "results": [
    {
      "chunk_id": "chunk_1",
      "tagged_content": "İçerik...<vquestion>q_123</vquestion>",
      "selected_question_id": "q_123",
      "matching_reason": "Konu uyumu"
    }
  ]
}
```

### 2. Markdown Rapor (`evaluation_report.md`)
- Her chunk için detaylı analiz
- Eşleştirme gerekçeleri
- Özet istatistikler

## 🧠 Agentic Algoritma

### Basit Decision Process
```
FOR each chunk:
    1. GPT-4o → "Bu chunk hangi fizik konusunu anlatıyor?"
    2. GPT-4o → "Bu 50 soru arasından en uygun hangisi?"
    3. Constraint check → "Bu soru daha önce kullanıldı mı?"
    4. Embed → "<vquestion>selected_id</vquestion>"
```

### Seçim Kriterleri
1. **Konu uyumu** (en önemli)
2. **Zorluk seviyesi uygunluğu**
3. **Eğitsel değer**
4. **Chunk içeriğini test etme kapasitesi**

## 📈 Değerlendirme Metrikleri

- ✅ **Completeness**: 11/11 chunk eşleşti mi?
- ✅ **Uniqueness**: Her soru 1 kez kullanıldı mı?
- ✅ **Relevance**: GPT-4o reasoning quality
- ✅ **Format**: XML tag doğru mu?

## 🎯 Notebook İçeriği

### Cell 1: Setup & Dependencies
Gerekli kütüphaneler ve imports

### Cell 2: Data Loading
JSON dosyalarını yükleme fonksiyonları

### Cell 3: Simple Agentic Matcher
Ana matcher sınıfı ve reasoning logic

### Cell 4: Matching Logic
Eşleştirme workflow'u ve API key ayarları

### Cell 5: Output Parser & Report Generator
Sonuç raporlama ve markdown oluşturucu

### Cell 6: Main Execution
Ana çalıştırma workflow'u

## 💡 Agentic Simplicity

### Single Agent Approach
- ❌ LangChain kompleksitesi
- ❌ Multiple agent coordination  
- ❌ Complex state management
- ✅ Direct GPT-4o calls
- ✅ Simple decision logic
- ✅ Clear reasoning chain

## 🚨 Önemli Notlar

1. **API Key**: OpenAI API key'inizi notebook'ta güncellemeyi unutmayın
2. **Veri Dosyaları**: `data/` klasöründeki JSON dosyaları gerekli
3. **İnternet Bağlantısı**: GPT-4o API çağrıları için gerekli
4. **Maliyet**: Her çalıştırma OpenAI API kullanımı yapar

## 🏆 Başarı Hedefi

**"Basit ama akıllı"** - Kompleks framework kullanmadan agentic reasoning ile kaliteli eşleştirme yapmak.

### Demo Flow
1. **Input**: 2 JSON dosyası
2. **Process**: Jupyter notebook run
3. **Output**: Matched JSON + Evaluation MD
4. **Time**: < 5 dakika execution

---

*"Simplicity is the ultimate sophistication"* - Leonardo da Vinci 🎨
