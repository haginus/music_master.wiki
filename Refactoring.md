Inițial, tot serviciul ce se ocupa cu stocarea și manipularea datelor legate de piese și index era conținut într-un singur fișier, `Songs.py`, fiind o multitudine de funcții procedurale.

Am decis să modific acest cod și am abordat această problemă prin paradigma programării orientate pe obiect:
* am spart codul în mai multe bucăți: partea care se ocupă de memorarea și modificarea pieselor și cea care se ocupă de index
* le-am implementat sub formă de clase Singleton și am mai dezvoltat o clasă „părinte” care le folosește pe cele două mai mici și comunică de asemenea cu interfața grafică.

Commit înainte de refactor: [681ea06](https://github.com/haginus/music_master/blob/681ea06cc2ede8337852f5550aace84cd92ea636/Songs.py)