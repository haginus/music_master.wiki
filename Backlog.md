
### Front-end
- [x] Chatbox
- [x] Trimiterea de cereri AJAX către back-end pentru răspuns la query
- [x] Posibilitatea adăugării, editării și ștergerii pieselor (în zona de admin)
- [x] Înfrumuțesarea zonelor de adăgare/editare piese în zona de admin
- [x] Verificare sintaxă versuri la adăugarea pieselor
### Back-end
- [x] Adăugare de piese
- [x] Adăugarea pieselor în index
- [x] Editarea/Ștergerea pieselor și reindexarea, respectiv scoaterea din index
- [x] Salvarea pieselor și indexului în fișiere, pentru persistență
- [x] Funcție de interpretare a query-ului introdus de utilizator
- [x] Funcție de căutare în index
- [x] Funcție de găsire a continuării cântecului
- [x] Funcție de adăugat emoji (pe baza unui dicționar)
- [x] Funcție de răpuns în JSON la query
- [x] Flask/Pagina principală
- [x] Flask/Zona de admin
- [x] Flask/Sistem de logare pentru admini (în prezent oricine poate accesa zona de admin)
#### Bugs
- [x] Există posibilitatea ca ștergerea pieselor să se fi stricat din cauza modificării metodei de indexare.
- [x] Dacă nu există fișierele `songs.pkl` și `lyrics.pkl` care stochează cântecele și indexul, programul dă eroare. Ar trebui să le inițializeze cu două dicționare goale.