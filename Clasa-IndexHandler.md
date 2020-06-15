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
  "PIESĂ1": [  # 'sa' intra pe poziții consecutive pentru fiecare dintre liste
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
  "PIESĂ1": [  # 'citesc' intră pe poziții consecutive doar pe a doua listă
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