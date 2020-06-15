## Clasa IndexService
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

### Funcția add_song(self, title, artists, lyrics)
Această funcție ia drept parametri titlul melodiei, artiștii sub forma unei liste și versurile acesteia. Le pasează mai departe funcției cu aceeași signatură din interiorul clasei `SongHandler` și apoi apelează funcția `index_lyrics` din clasa `IndexHandler` pentru a indexa piesa respectivă. Dacă acest proces decurge cum trebuie, va returna un dicționar cu câmpul `success=True` și câmpul `song_id`. Altfel va returna un dicționar cu câmpul `success=False`.

### Funcția edit_song(self, song_id, title, artists, lyrics)
Această funcție ia drept parametri id-ul melodiei, titlul, artiștii sub forma unei liste și versurile acesteia. Le pasează mai departe funcției cu aceeași signatură din interiorul clasei `SongHandler`, se asigură că a eliminat din index versurile anterioare ale piesei și apoi apelează funcția `index_lyrics` din clasa `IndexHandler` pentru a o reindexa. Dacă acest proces decurge cum trebuie, va returna un dicționar cu câmpul `success=True` și câmpul `song_id`. Altfel va returna un dicționar cu câmpul `success=False`.

### Funcția delete_song(self, song_id)
Apelează funcția cu aceeași signatură din clasa `SongHandler`, îndepărtându-se astfel piesa din dicționar. Apoi apelează `remove_from_index` din clasa `IndexHandler` pentru a înlătura și părțile indexate. Va returna un dicționar cu câmpul `success=True` dacă procesul a funcționat corect, altfel `success=False`.