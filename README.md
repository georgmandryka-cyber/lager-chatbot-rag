# Lager-Chatbot (RAG)

Ein Chatbot, der Fragen zu Lager-Arbeitsanweisungen beantwortet, nur anhand der eigenen Dokumente.

## So funktioniert es
1. Alle .txt-Dateien aus dem Ordner werden eingelesen, eine Zeile ist ein Textstück.
2. Die Textstücke werden mit Embeddings (sentence-transformers, paraphrase-multilingual-MiniLM-L12-v2) in Vektoren umgewandelt.
3. Zu einer Frage werden die 3 ähnlichsten Textstücke gesucht. Liegt der beste Treffer unter der Schwelle (0.35), antwortet der Bot, dass er nichts gefunden hat.
4. Die Claude-API formuliert die Antwort nur aus diesen Treffern und nennt die Quelle.

## Neue Anweisung hinzufügen
Eine neue .txt-Datei in den Ordner legen, der Code muss nicht geändert werden.

## Benutzen
- Notebook in Google Colab öffnen
- API-Key als Colab-Secret ANTHROPIC_API_KEY anlegen
- Zellen ausführen. Fehlt der Ordner, werden Beispieldateien angelegt.

## Technik
Python, sentence-transformers, Anthropic-API, Google Colab
