## Struktura folderów
Folder **Data** zawiera **kategorie**, które są **folderami**.

Każda **kategoria** zawiera **pliki**, które są **listami**. **Nazwa listy to nazwa pliku.**


* **name** - nazwa zadania
* **done** - status czy zadanie zostało wykonane czy nie true/false (Checkbox)
* **urgentState** - stopień pilności od 1 do 3. 1 - low, 2- medium, 3 - high
* **date** - data. Jeśli jej nie ma, gdyż to jest parametr opcjonalny to jest to pusty string.
* **description** - opis
* **subtasks.Count** - liczba elementów na liście z podzadaniami

## Struktura pliku listy
name;done;urgentState;date;description;subtasks.Count

name;done;urgentState;date;description;subtasks.Count

name;done;urgentState;date;description;subtasks.Count



***
### Jeśli występują subtaski to wygląda to tak:

_name;done;urgentState;date;description;**3**_

subtask_name;done;urgentState;date;description;0

subtask_name;done;urgentState;date;description;0

subtask_name;done;urgentState;date;description;0

_name;done;urgentState;date;description;subtasks.Count_

_name;done;urgentState;date;description;subtasks.Count_


***

_Jeśli jakieś zadanie ma subtaska, to liczba na końcu będzie różna od 0, a w zasadzie to większa od 0. Pod spodem będzie się znajdowało tyle subtasków ile głosi ta liczba._

