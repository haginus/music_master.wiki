Această clasă de tip Singleton gestionează piesele salvate în pseudo baza noastră de date (fișiere Pickle). Piesele sunt salvate în dicționarul `songs` sub forma de obiecte ale clasei `Song`, ce are 4 proprietăți: ID (tip UUID), titlu, artiști (listă de string-uri), versuri. Constructorul acestei clase generează automat un ID folosind librăria `uuid`.  
```python
class Song:
    def __init__(self, title, artists, lyrics):
        self.title = title
        self.lyrics = lyrics.replace('\u2026', '...')  # replace unicode char '...' with 3 dots
        self.artists = artists
        self.id = uuid.uuid4()  # generates unique ID for the new song
```

### Constructorul clasei SongHandler
La instanțierea clasei `SongHandler` este rulată funcția privată `_load_files`, ce are rolul de a încărca din fișierul `songs.pkl` piesele salvate.

### Funcția _load_files(self)
Încarcă piesele din fișier. În cazul în care fișierul nu există, apelează `reset_db` care le va crea.
```python
    def _load_files(self):
        try:
            f = open('songs.pkl', 'rb')
            self.songs = pickle.load(f, encoding='bytes')
            f.close()
        except FileNotFoundError:
            self.reset_db()
```

### Funcția _save_files(self)
Are rolul de a salva în fișier conținutul dicționarului. Față de `_load_files`, care tratează excepțiile în interior, această funcție ridică excepțiile spre funcțiile care o apelează (în speță cele ce modifică piesele). Astfel, acestea vor cunoaște eroarea.
```python
    def _save_files(self):
        f = open("songs.pkl", "wb")
        pickle.dump(self.songs, f)
        f.close()
```

### Funcția reset_db(self)
Reinițializează dicționarul `songs` cu unul gol și apoi apelează `_save_files` pentru salvarea modificărilor.
```python
    def reset_db(self):
        self.songs = {}
        self._save_files()
```

### Funcția get_song(self, song_id)
Primește song_id drept string. Încearcă să instanțieze un obiect de tip UUID. Dacă acest lucru eșuează, înseamnă că ID-ul nu este valid. Altfel, se verifică dacă ID-ul este prezent în dicționar și se returnează piesa.

```python
    def get_song(self, song_id):
        try:
            song_id = uuid.UUID(song_id)
            if song_id in self.songs:
                return self.songs[song_id]
            else:
                return None
        except TypeError:  # if we could not make a UUID out of the song_id string
            return None
```

### Funcția get_songs(self)
Returnează dicționarul de piese.

```python
    def get_songs(self):
        return self.songs
```

### Funcția add_song(self, title, artists, lyrics)
Crează un obiect de tip `Song` și îl inserează în dicționar. Dacă actualizarea fișierului reușește, returnează obiectul creat.

```python
    def add_song(self, title, artists, lyrics):
        song = Song(title, artists, lyrics)  # create a song object (constructor generates unique ID)
        self.songs[song.id] = song  # add song to the song dictionary
        try:
            self._save_files()
            return song
        except IOError:
            return None
```

### Funcția edit_song(self, song_id, title=None, artists=None, lyrics=None):
Unii parametri pot fi excluși, dacă corespunzătorul câmp al obiectului nu se modifică. La fel ca funcția de adăugare, cere actualizarea fișierului Pickle și returnează noul obiect cântec.
```python
    def edit_song(self, song_id, title=None, artists=None, lyrics=None):
        song = self.get_song(song_id)  # get the
        if title is not None:
            song.title = title
        if artists is not None:
            song.artists = artists
        if lyrics is not None:
            song.lyrics = lyrics
        self.songs[song.id] = song  # save the song to dict
        try:
            self._save_files()
            return song
        except IOError:
            return None
```

### Funcția delete_song(self, song_id)
Încearcă să obțină după `song_id` cântecul. Dacă acesta nu există ștergerea nu poate avea succes (practic nu avem ce să ștergem). Altfel, procedăm la eliminarea din dicționar a cântecului și apelăm `_save_files` pentru actualizarea fișierului.
```python
    def delete_song(self, song_id):
        song = self.get_song(song_id)
        if song is None:
            return {'success': False}
        del self.songs[song.id]
        try:
            self._save_files()
            return {'success': True, 'song_id': song.id}  # return a success message with the song ID
        except IOError:
            return {'success': False}
```


