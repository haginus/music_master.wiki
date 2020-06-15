# Music Master

## Descrierea proiectului

Music Master este o aplicație stil chat care așteaptă de la utilizator un mesaj ce conține o bucată dintr-o melodie, iar apoi răspunde cu următoarele versuri ale acesteia.

Implementarea acestei aplicații s-a realizat în Python, utilizând Flask pentru a implementa interfața grafică cu utilizatorul.

### Despre Python<sup> 1</sup>
Python este un limbaj de programare interpretat, de nivel înalt, orientat pe obiecte, cu semantică dinamică. Nivelul său înalt construit în structuri de date, combinat cu tastarea dinamică și legarea dinamică, îl fac foarte atractiv pentru dezvoltarea rapidă a aplicațiilor. Python acceptă module și pachete, fapt ce încurajează modularitatea programului și reutilizarea codului. https://www.python.org/doc/essays/blurb/

### Despre Flask<sup> 2</sup>
Flask face parte din categoriile micro-framework-urilor web. Micro-framework-ul este, în mod normal, un cadru cu dependențe mici sau chiar deloc de bibliotecile externe. Acest lucru are și avantaje: framework-ul este ușor, există o mică dependență de actualizare, iar erorile de securitate sunt minime.
https://pymbook.readthedocs.io/en/latest/flask.html
## User stories

## Structura programului
Music Master este un program simplu, ce este structurat în două părți: partea de algoritmică (ce se ocupă de furnizarea răspunsului utilizatorului) și partea de interfață grafică implementată pe web, cu ajutorul Flask.

### Clasa IndexService
Această clasă este serviciul ce asigură puntea de legătură între algoritm și interfața grafică. Este implementată sub forma unui Singleton și se folosește de două clase: `SongHandler` și `IndexHandler`.
```python
class IndexService:
    __instance = None

    @staticmethod
    def get_instance():
        if IndexService.__instance is None:
            IndexService()
        return IndexService.__instance

    def __init__(self):
        if IndexService.__instance is not None:
            raise Exception("This class is a singleton!")
        else:
            IndexService.__instance = self
            self.song_handler = SongHandler.SongHandler.get_instance()
            self.index_handler = IndexHandler.IndexHandler.get_instance()
    ...
```

#### Funcția add_song(self, title, artists, lyrics)
Această funcție ia drept parametri titlul melodiei, artiștii sub forma unei liste și versurile acesteia. Le pasează mai departe funcției cu aceeași signatură din interiorul clasei `SongHandler` și apoi apelează funcția `index_lyrics` din clasa `IndexHandler` pentru a indexa piesa respectivă. Dacă acest proces decurge cum trebuie, va returna un dicționar cu câmpul `success=True` și câmpul `song_id`. Altfel va returna un dicționar cu câmpul `success=False`.

#### Funcția edit_song(self, song_id, title, artists, lyrics)
Această funcție ia drept parametri id-ul melodiei, titlul, artiștii sub forma unei liste și versurile acesteia. Le pasează mai departe funcției cu aceeași signatură din interiorul clasei `SongHandler`, se asigură că a eliminat din index versurile anterioare ale piesei și apoi apelează funcția `index_lyrics` din clasa `IndexHandler` pentru a o reindexa. Dacă acest proces decurge cum trebuie, va returna un dicționar cu câmpul `success=True` și câmpul `song_id`. Altfel va returna un dicționar cu câmpul `success=False`.

#### Funcția delete_song(self, song_id)
Apelează funcția cu aceeași signatură din clasa `SongHandler`, îndepărtându-se astfel piesa din dicționar. Apoi apelează `remove_from_index` din clasa `IndexHandler` pentru a înlătura și părțile indexate. Va returna un dicționar cu câmpul `success=True` dacă procesul a funcționat corect, altfel `success=False`.