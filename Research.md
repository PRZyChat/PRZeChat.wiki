# Langsmith vs MLFlow

## Cena

- MLFlow jest **całkowicie darmowy**, natomiast wymaga hostingu (koszt hostowania ciężko oszacować, bo jest zależny od naszej sytuacji - jesteśmy w stanie hostować MLFlow na udostępnionym nam serwerze?)
- LangSmith jest **płatny**: wg. [strony usługi](https://www.langchain.com/pricing-langsmith) potrzebna nam jedna z licencji:
    - Startup, której zasady są do uzgodnienia
    - Developer na 1 dewelopera, logowanie 5 tysięcy rozmów za darmo (logowanie kolejnych jest możliwe, ale płatne) - bezpłatne
    - Plus na 5 deweloperów, logowanie 10 tysięcy rozmów w cenie (logowanie kolejnych j.w.) - 39$ na dewelopera miesięcznie
Nadprogramowe rozmowy wyceniane są na 0.5$ na tysiąc rozmów z 14-dniowym czasem przechowywania.

## Funkcjonalność

### LangSmith

LangSmith pozwala na:

- zapisywanie przebiegów rozmów,
- przeglądanie przebiegów,
- używanie przebiegów jako historii rozmowy (tzn. przy odpowiednim setupie można używać LangSmith do kontynuowania [poprzednich czatów](https://docs.smith.langchain.com/observability/how_to_guides/threads#code-example))
- ewaluację modelu z użyciem własnych metryk oraz zbiorów danych oraz LLM-as-a-Judge
- wygodną inżynierię promptów przy pomocy prostego w użyciu UI

Do zalet można zaliczyć bardzo prostą implementację w Pythonie oraz SDK dostępne zarówno w Pythonie, jak i w TypeScripcie - niezależnie od użytej przez nas technologii frontendowej i backendowej, łatwo byłoby zaimplementować integrację z LangSmith.

### MLFlow

MLFlow powala na:

- zapisywanie par zapytanie-odpowiedź (możliwe jest też dodawanie tagów, tak aby na przykład grupować takie pary w rozmowę)
- składanie promptów, parametrów i modeli LLM wraz z zlockowanymi wersjami zależności (reprodukowalność eksperymentów)
- ewaluowanie modeli, promptów
    - zaimplementowane metryki, takie jak rougeL, Flesch Kincaid, BLEU oraz możlwiość użycia LLM-as-a-Judge
- [serwowanie](https://mlflow.org/docs/latest/deployment) spakowanych modeli w kontenerze lub na lokalnym serwerze
    - [Dokumentacja](https://mlflow.org/docs/latest/deployment/deploy-model-locally#local-inference-server-spec) sugeruje, że powstałe w ten sposób REST API nie jest od razu kompatybilne z OpenAI API.

MLFlow udostępnia oficjalną paczkę dla Pythona, natomiast dla TypeScript dostępne jest [nieoficjalne SDK](https://github.com/yuhsak/mlflow).

## Podsumowanie

MLFlow ma dużo zalet (z czego główną jest uczciwa cena), natomiast funkcjonalność tej platformy mocno wskazuje, że jest to bardziej rozwiązanie skierowane pod eksperymentowanie i testowanie modeli, natomiast płatny LangSmith jest opcją dedykowaną aplikacjom opartym na LLMach.

W przypadku LangSmith, przy 100 użytkownikach i założeniu 1-5 konwersacji dziennie, limit 10 (lub 5) tysięcy rozmów miesięcznie powinien wystarczyć, natomiast należy pamiętać o ich czasie ważności - jest to 14 dni dla *basic traces* i 400 dniach dla *extended traces* (które są znaaaaacznie droższe - 4.50$ za 1 tysiąc).
W przypadku MLFlow ogranicza nas tylko i wyłącznie nasza własna baza danych.