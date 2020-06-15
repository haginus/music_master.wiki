Această clasă Singleton gestionează indexul. Drept membru are un dicționar în care indexul este salvat.

## Structura indexului
Pentru fiecare cuvânt din cântece există o intrare în dicționar (cuvântul este cheia dicționarului). Valorile sunt liste de tuple-uri `(id_piesă, numărCuvânt, (începutCuvânt, sfârșitCuvânt))`, unde `numărCuvânt` reprezintă al câtelea cuvânt este cuvântul indexat în versurile piesei, iar `începutCuvânt` și `sfârșitCuvânt` sunt pozițiile de început și sfârșit în string-ul de versuri.

De exemplu, dacă indexăm cântecul cu ID = 1 și versurile „te-am ales, pe tine te-am ales”, indexul arată așa:
```python
{
  "te": [(1, 0, (0, 1)), (1, 5, (20, 21))],
  "am": [(1, 1, (3, 4)), (1, 6, (23, 24))],
  "ales": [(1, 2, (6, 9)), (1, 7, (26, 29))],
  "pe": [(1, 3, (12, 13))],
  "tine": [(1, 4, (15, 18))],
}
```

## Căutarea în index
Algoritmul pentru căutarea în index primește o listă de cuvinte consecutive pe care trebuie să le identifice în piese. Pseudocod:
1. Pentru fiecare cuvânt din lista de cuvinte `S` verificăm dacă acesta se află în index.
   1. dacă un cuvânt din listă nu există în dicționar, atunci nu avem rezultat și ne oprim.
2. Inițializăm un dicționar `trace`.
3. Pentru fiecare piesă care conține primul cuvânt, se crează o intrare (sub formă de listă) în dicționarul `trace` cu cheia `id_piesă`
   1. pentru fiecare apariție a cuvântului în piesă se adaugă o listă cu primul element numărCuvânt
4. Pentru fiecare cuvânt, începând cu al doilea din lista `S`:
   1. Pentru fiecare piesă care îl conține verificăm în trace dacă numărul acestuia este consecutiv pentru ultimul element în listele din `trace[id_piesă]` și îl introducem unde se potrivește
5. Creăm lista de ocurențe `R`.
5. Pentru fiecare piesă din `trace`:
   1. Pentru fiecare listă:
       1. dacă lungimea listei este egală cu lungimea listei `S`, adăugăm perechea `(id_piesă, ulCuv + 1)`, unde `ulCuv` este numărul ultimului cuvânt din listă
6. Dacă lungimea lui `R` este 0, atunci nu există rezultate.
7. Altfel, rezultatele sunt în `R`.

### Exemplu de parcurgere
Să presupunem că avem piesa `PIESĂ1` cu versurile „ador să mănânc, ador să citesc ...” și piesa `PIESĂ2` cu versurile „ador citesc”. Dorim să căutăm `ador să citesc`.

Toate cuvintele se află în index. `S = ['ador', 'sa', 'citesc']`
Creăm `trace` luând primul cuvânt:
```python
{
  "PIESĂ1": [
    [0], [3]
  ],
  "PIESĂ2": [
    [0]
  ]
}
```
`PIESĂ1` conține 'ador' pe pozițiile 0 și 3. `PIESĂ2` conține 'ador' pe poziția 0.
Luăm cuvântul 'sa':
```python
{
  "PIESĂ1": [  # 'sa' intră drept consecutiv pentru fiecare dintre liste
    [0, 1], [3, 4]  
  ],
  "PIESĂ2": [
    [0]  # 'sa' nu intră aici (nu există în PIESĂ2)
  ]
}
```
Luăm cuvântul 'citesc':
```python
{
  "PIESĂ1": [  # 'citesc' intră drept consecutiv doar pe a doua listă
    [0, 1], [3, 4, 5]  
  ],
  "PIESĂ2": [
    [0, 1]  # 'citesc' intră și aici
  ]
}
```
Am terminat cuvintele. Observăm că singura listă de lungime 3 (lungimea lui s) este în `trace[PIESĂ1]`: `[3, 4, 5]`.
Adăugăm în `R` perechea `(PIESĂ1, 6)`.

Deci, continuarea pentru interogare este în `PIESĂ1`, de la al 6-lea cuvânt.

## Implementare
### Funcția index_lyrics(self, song)
Ia drept parametru un obiect `Song` și se folosește ce membrii săi ID și versuri pentru a indexa piesa, conform structurii definite mai sus.

Înainte să indexeze efectiv, face toate literele din versuri minuscule și le elimină diacriticele. Cratimele sunt transformate în spații, iar celelalte semne de punctuație sunt eliminate.

Sparge string-ul de versuri în cuvinte (folosind ca separator spațiu) și apoi începe indexarea.

Pentru fiecare cuvânt, se elimină din interiorul acestuia părțile înconjurate de paranteze rotunde, care nu trebuie indexate, iar ce rămâne va fi indexat.

```python
    def index_lyrics(self, song):
        lyrics = song.lyrics
        lyrics = unidecode.unidecode(lyrics.lower())  # remove diacritics and lower the chars
        to_index = [(m.group(0), (m.start(), m.end())) for m in re.finditer(r"[\(\)\d\w]+", lyrics)]  # break into words
        for index in range(len(to_index)):  # for every (word, wordStart, wordEnd) tuple
            tp = to_index[index]  # get tuple
            word = tp[0]
            word = re.sub(r"\([^\(\)]*\)", '', word)  # regex to remove parts that won't be indexed
            if len(word) == 0:  # if nothing is left, ie: word is of form '(abc)' we don't index it
                continue
            res = (index, tp[1])  # construct tuple of wordCount and wordStart
            prev = []
            if word in self.lyrics_dict:
                # if this word is in index get the previous list, otherwise we have a blank list
                prev = self.lyrics_dict[word]
            prev.append((song.id, res[0], res[1]))  # append to previous list
            self.lyrics_dict.update({word: prev})  # update word with its new list of tuples
        try:
            self._save_files()
            return {'success': True}
        except IOError:
            return {'success': False}
```

### Funcția remove_from_index(self, song)
Face aceleași pregătiri ca funcția de indexare, însă în loc să introducă în index versurile, aceasta le scoate.
```python
    def remove_from_index(self, song):
        """
        Takes a song and removes it from index
        Index for is index[word] = List of (songId, wordCount, (wordStart, wordEnd))
        """
        lyrics = song.lyrics
        lyrics = unidecode.unidecode(lyrics.lower())  # remove diacritics and lower the chars
        to_index = [(m.group(0), (m.start(), m.end())) for m in re.finditer(r"[\(\)\d\w]+", lyrics)]  # break into words
        for index in range(len(to_index)):  # for every (word, wordStart, wordEnd) tuple
            tp = to_index[index]  # get tuple
            word = tp[0]  # get word
            word = re.sub(r"\([^\(\)]*\)", '', word)  # regex to remove parts that were not indexed
            if len(word) == 0:  # if nothing is left, ie: word is of form '(abc)' we don't have anything to remove
                continue
            res = (index, tp[1])  # construct tuple of wordCount and wordStart
            prev = self.lyrics_dict[word]  # get the word in index
            prev.remove((song.id, res[0], res[1]))  # remove occurrence marking this song
            if len(prev) == 0:
                # if there are no other occurrences of this word in other songs remove it from index
                del self.lyrics_dict[word]
            else:
                self.lyrics_dict.update({word: prev})  # else just update with the new tuple list
        try:
            self._save_files()
            return {'success': True}
        except IOError:
            return {'success': False}
```

### Funcția find_lyrics(self, to_index)
Funcția care implementează algoritmul de căutare expus mai sus. Aceasta returnează o listă de potriviri `(id_piesă, cont)`, unde `cont` reprezintă unde se sfârșește ultimul cuvânt al potrivirii în string-ul de versuri al piesei.
```python
    def find_lyrics(self, to_index):
        """
        Gets a song part and returns continuation (if any).
        """
        for index in range(len(to_index)):  # for every word in this song part
            to_index[index] = unidecode.unidecode(to_index[index].lower())
            if to_index[index] not in self.lyrics_dict:
                # if any of the words is not in the index then we don't have a match
                return {'found': False}
        trace = {}
        # following things are deeply discussed in the documentation
        for (song_id, word_index, char_index) in self.lyrics_dict[to_index[0]]:
            # we create a trace starting with the first word of the song part
            if song_id in trace:
                trace[song_id].append([(word_index, char_index)])
            else:
                trace[song_id] = [[(word_index, char_index)]]
        # trace is a dict with song IDs as keys and lists of successor words
        # for every occurrence of the first word as values
        for index in range(1, len(to_index)):  # for every second to last word in the song part
            word = to_index[index]
            has_cont = False
            for_songs = {}
            for (song_id, word_index, char_index) in self.lyrics_dict[word]:
                # we get all occurrences of that word in all songs
                if song_id in for_songs:
                    for_songs[song_id].append((word_index, char_index))
                else:
                    for_songs[song_id] = [(word_index, char_index)]
            for key in trace:  # for every song candidate in trace
                if key in for_songs:  # we check whether that song has our word
                    for occ in for_songs[key]:  # for every occurrence of the word in this song
                        for trace_list_index in range(len(trace[key])):
                            # for every list of successor words in song trace
                            if index - 1 < len(trace[key][trace_list_index]):
                                # check if count of word matches continuation
                                if trace[key][trace_list_index][index - 1][0] + 1 == occ[0]:  # and words match
                                    trace[key][trace_list_index].append(occ)  # then append to the trace
                                    has_cont = True
                                    # and mark that this sequence exists in one of these songs (for now)
            if not has_cont:  # if none of the songs did match these conditions we stop (this query will return nothing)
                break
        found_songs = []

        for key in trace:  # we construct the found songs list
            for occ in trace[key]:
                if len(occ) == len(to_index):  # we check if the length of the query
                    # is equal to the length of the successive words, and if so we add to the list the song id
                    # and the next word position in the lyrics string
                    found_songs.append((key, occ[len(occ) - 1][1][1]))
        if len(found_songs) > 0:  # if there are found songs
            return {'found': True, 'songs': found_songs}  # return the list

        return {'found': False}
``` 