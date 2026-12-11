# ml
# EkoDecyzja 2.0 – Multimodalny Asystent Segregacji Odpadów AI

**EkoDecyzja 2.0** to działający prototyp aplikacji wykorzystującej duże modele językowe (**Google Gemini API**) oraz interfejs graficzny (**Gradio**) do wspierania prawidłowej segregacji odpadów w Polsce. Aplikacja rozwiązuje problem nieintuicyjnych wyjątków w systemie 5 frakcji oraz różnic w lokalnych przepisach gminnych, umożliwiając analizę zarówno na podstawie **opisu tekstowego**, jak i **zdjęcia odpadu**.

---

##  Główne funkcjonalności

* **Analiza multimodalna (Tekst + Obraz):** Użytkownik może wpisać nazwę przedmiotu (np. *„tłusty karton po pizzy”*, *„paragon fiskalny”*) lub wgrać jego zdjęcie – model AI rozpoznaje obiekt, materiał i ewentualne symbole recyklingu.
* **Kontekst lokalny (wybór miasta):** Uwzględnianie wytycznych dla konkretnych polskich miast (Kraków, Warszawa, Wrocław, Gdańsk, Poznań, Katowice lub zasady ogólne).
* **Ustrukturyzowane karty wyników (Structured Outputs):** Model zwraca dane w ścisłym schemacie JSON (`Pydantic`), dzięki czemu interfejs generuje kolorowy baner odpowiadający barwie właściwego pojemnika (niebieski, żółty, zielony, brązowy, grafitowy dla zmieszanych lub czerwony dla PSZOK/elektrośmieci).
* **Instrukcja przygotowania odpadu:** Wskazówki krok po kroku, jak rozdzielić opakowania wielomateriałowe przed wyrzuceniem.
* **Historia sesji:** Automatyczny zapis ostatnich 10 zapytań w tabeli pod formularzem.

---

## Instrukcja uruchomienia

### Opcja A: Uruchomienie w chmurze (Google Colab – zalecane)
1. Otwórz plik `EkoDecyzja_2_0.ipynb` w środowisku [Google Colab](https://colab.research.google.com/).
2. Wygeneruj bezpłatny klucz API w [Google AI Studio](https://aistudio.google.com/).
3. W panelu bocznym Google Colab kliknij ikonę **kluczyka (Secrets)** i dodaj nowy sekret o nazwie `GEMINI_API_KEY`, wklejając swój klucz (włącz przełącznik *Notebook access*).
4. Uruchom kolejno komórkę instalacyjną oraz komórkę główną aplikacji.
5. Korzystaj z interfejsu bezpośrednio pod komórką lub kliknij wygenerowany link `https://*.gradio.live`.

### Opcja B: Uruchomienie lokalne (Python 3.10+)
1. Sklonuj repozytorium:
   ```bash
   git clone [https://github.com/TWOJ_LOGIN/EkoDecyzja-AI.git](https://github.com/TWOJ_LOGIN/EkoDecyzja-AI.git)
   cd EkoDecyzja-AI
