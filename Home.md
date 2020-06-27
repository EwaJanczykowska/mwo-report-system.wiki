
***
# Welcome to the mwo-report-system wiki!

#####  Zadaniem programu jest obsługa raportowania czasu poświęconego w projektach. 
#####  Danymi wejściowymi są pliki Excel (xls), które mają nazwę złożoną z nazwiska i imienia dewelopera (np. Kowalski_Jan.xls).

#####  Każdy plik zawiera wewnątrz skoroszyty, które reperezentują poszczególne projekty.
#####  Każdy skoroszyt posiada dane umieszczone w 3 kolumnach: 

>       Data           Zadanie          Czas [h]
>       =============================================
>       2019-02-01     Spotkanie           5

#####  Pliki są umiesczone na dysku wg struktury 

>       <ROK>/<MIESIĄC>/<PLIK.XLS>:

Możliwe są do generowania następujące raporty:
1. Liczba godzin poświęcona na realizację projektów przez każdego pracownika

>       Nazwisko i imie      Godziny  [h]
>       =============================================
>       Kowalski Jan            34.7     

2. Liczba godzin poświęcona na każdy projekt

>       Nazwa projektu   Godziny [h]  
>       =============================================
>       Projekt_1          34     

3. Liczba godzin w poszczególnych projektach dla każego pracownika
>       Nazwisko i mię      Projekt_1      Projek_2     Projekt_3      SUMA [h]
>       =======================================================================
>       Kowalski Jan.          34            40            60           134

4. Top 10/20 najbardziej czasochlonnych zadań
>       Zadanie              Godziny  [h]         Nazwa projektu
>       =======================================================
>       Spotkanie               46                Projekt 1. 
>       Implementacja            6                Projekt 2.                
5. Raport opcjonalny -  Liczba godzin na zadania spełniające określoną frazę (np. zawiera "spotkanie")
>       Zadanie                    Godziny [h]
>       =============================================
>       Spotkanie z klientem.         456`
>       Spotkanie                      45`