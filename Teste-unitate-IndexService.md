Pentru testarea corectitudinii funcțiilor de adăugare, editare, ștergere, indexare și deindexare s-au construit 5 teste, prezente în [/tests/tests.py](https://github.com/haginus/music_master/blob/master/tests/tests.py).

## Testul 1 (test_not_indexed)
Acest test verifică comportamentul adecvat al algoritmului de indexare în momentul când întâlnește o secvență învelită în paranteze, ce nu trebuie indexată conform sintaxei. Indexăm un cântec cu versurile `"[nu pot să cred că m-ai uita(aa)t\nnu înțeleg oare de ce ai plec(aaa)t?!]"` și căutăm după `nu pot sa cred ca m-ai uitat`. Ne așteptăm să obținem `nu înțeleg oare de ce ai plecaaat?!`.
```python
    def test_not_indexed(self):
        """
            We check if the (not_indexed) syntax is working
        """
        index_service = IndexService.get_instance()
        index_service.reset_db()
        index_service.add_song("Vino la mine", ["N&D"],
                               "[nu pot să cred că m-ai uita(aa)t\nnu înțeleg oare de ce ai plec(aaa)t?!]")

        res = index_service.complete_lyrics("nu pot sa cred ca m-ai uitat", False)  # we run this query
        self.assertTrue(res['found'])  # expect to find a match
        self.assertEqual(res['response']['text'], "nu înțeleg oare de ce ai plecaaat?!")  # which should be exactly
```
## Testul 2 (test_double_encounter)
Există cântece în care anumite secvențe se repetă, precum _„**dincolo de** noapte e zi, **dincolo de** nori nimeni nu ne va găsi”_. Vom interoga „dincolo de nori”.

Dorim astfel să testăm faptul că algoritmul nu se blochează la primul „dincolo de”.
```python
    def test_double_encounter(self):
        index_service = IndexService.get_instance()
        index_service.reset_db()
        index_service.add_song("Dincolo de noapte e zi", ["Nicola"],
                               "[dincolo de noapte e zi\ndincolo de nori nimeni nu ne va găsi]\n"
                               "[și cerul ne va zâmbi, cum mi-ai promis...]")

        # we have 'dincolo de' repeating
        # we want to get 'dincolo de nori'
        res = index_service.complete_lyrics("dincolo de nori", False)  # we run this query
        self.assertTrue(res['found'])  # expect to find a match
        self.assertEqual(res['response']['text'], "nimeni nu ne va găsi")  # which should be exactly
```
De asemenea, testăm dacă este respectată semnificația parantezelor pătrate, ce definesc părțile piesei. Chiar dacă mai există un vers după, există o paranteză pătrată ce marchează sfârșitul părții, iar continuarea are lungimea de cuvinte mai mare decât 4 (altfel se mai adăuga o parte la continuare). Deci ne așteptăm să primim „nimeni nu ne va găsi”.

## Testul 3 (test_same_segment_in_multiple_songs)
Într-un mod natural, o anume sintagmă interogată poate fi prezentă în mai multe cântece. Ne amintim că funcția `IndexHandler.find_lyrics` returnează o listă de forma `(id_piesă, indexContinuare)` cu toate ocurențele sintagmei, din care mai departe este aleasă o ocurență aleatorie de către funcția `IndexService.complete_lyrics`.

Totuși vrem să testăm că funcția chiar returnează corect mai multe rezultate. Prin urmare, vom insera două piese în care este prezentă sintagma comună „undeva-n balkani”. Păstrăm ID-urile pieselor inserate și verificăm apoi dacă ele există în rezultatul interogării după „undeva-n balkani”.

```python
    def test_same_segment_in_multiple_songs(self):
        """
            We will identify 2 songs with the same words which we are going to query
        """
        index_service = IndexService.get_instance()
        index_service.reset_db()
        song1 = index_service.add_song("Undeva-n Balkani", ["Puya"],
                                       "[Sud-Est, România, undeva-n balkani\n"
                                       "când aterizezi pe aeroporțile pline de bani!]\n"
                                       "[Is this, is this the life? I wanna live, I wanna carry on...]")

        song2 = index_service.add_song("Americandrim", ["Puya"],
                                       "[Undeva-n balkani sună a manele...\npăi mai demult, aici era Turcia, mă vere!]")

        res = index_service.index_handler.find_lyrics(['undeva', 'n', 'balkani'])

        song_ids = [res['songs'][i][0] for i in range(len(res))]  # we get the song IDs in the result
        self.assertTrue(res['found'])  # expect to find a match
        # expect to find our two different songs in the result
        self.assertTrue(song1["song_id"] in song_ids and song2["song_id"] in song_ids and len(song_ids) == 2)
```

## Testul 4 (test_remove_from_index_by_editing)
În acest test inserăm o piesă, verificăm dacă a fost indexată încercând o interogare cu o sintagmă din acea piesă. Apoi edităm sintagma respectivă. Astfel, sintagma ar trebui să dispară din index și să fie înlocuită cu modificarea. Deci dacă încercăm din nou interogarea, ar trebui să fie fără succes.

```python
    def test_remove_from_index_by_editing(self):
        """
            We will create a song, query by its words, then edit it and try again.
        """
        index_service = IndexService.get_instance()
        index_service.reset_db()
        song = index_service.add_song("O secundă", ["Simplu"],
                                      "[O secundă și mi-a fost de-ajuns\n"
                                      "am zărit-o, în inimă mi-a pătruns!]\n"
                                      "[Și mă simt fericit\nFiindcă ea e tot ce mi-am dorit!]")

        res = index_service.index_handler.find_lyrics("o secunda".split())  # we run this query
        self.assertTrue(res['found'])  # expect to find a match

        # we change the lyrics from 'o secunda' to 'un minut'
        index_service.edit_song(song_id=str(song["song_id"]), lyrics="[UN MINUT și mi-a fost de-ajuns\n"
                                                                     "am zărit-o, în inimă mi-a pătruns!]\n"
                                                                     "[Și mă simt fericit\nFiindcă ea e tot ce mi-am "
                                                                     "dorit!]")

        res = index_service.index_handler.find_lyrics("o secunda".split())  # we run this again
        self.assertFalse(res['found'])  # expect not to find a match

        res = index_service.index_handler.find_lyrics("un minut".split())  # we run this again
        self.assertTrue(res['found'])  # expect to find a match
```

## Testul 5 (test_delete_song)
În acest test verificăm dacă o piesă este ștearsă corespunzător. Inserăm o piesă, îi obținem ID-ul și apoi o ștergem. Încercăm să o obținem din nou după ID, lucru care ar trebui să eșueze.

```python
    def test_delete_song(self):
        """
            We will create and then delete a song.
        """
        index_service = IndexService.get_instance()
        index_service.reset_db()
        song = index_service.add_song("Dă-mi nopțile înapoi", ["A.S.I.A"],
                                      "[Dă-mi nopțile înapoi\n"
                                      "și zilele cu soare\n"
                                      "[Dă-mi visele înapoi\n"
                                      "chiar dacă știu că doare...\n")

        song_id = str(song["song_id"])

        song_obj = index_service.get_song(song_id)  # get the song by its ID
        self.assertTrue(song_obj is not None)  # expect it exists after we added it
        index_service.delete_song(song_id)
        song_obj = index_service.get_song(song_id)  # get the song by its ID
        self.assertFalse(song_obj is not None)  # we expect it not to exist after its removal
```
