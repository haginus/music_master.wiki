Interfața web implementată prin Flask conține 4 pagini principale:
* Prima pagină, vizibilă de toți utilizatorii

Și paginile din zona de administrare:
* Listă piese
* Adăugare piesă
* Editare piesă

## Prima pagină
Prezintă un chat-box aliniat în mijlocul paginii vertical și orizontal cu ajutorul căruia utilizatorul poate scrie interogări sub formă de mesaje.

### Funcția Flask
Este o funcție simplă care randează șablonul HTML:
```python
@app.route('/')
def main():
    return render_template("base.html")
```

```HTML
<!doctype html>
<html>
  <head>
    <title>Music Master</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}" type="text/css"/>
    <script src="{{ url_for('static', filename='scripts/main_page.js') }}" type="text/javascript"></script>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
  </head>
  <body>
    <div class="chat-box box">
      <div class="chat-box-inner">
        <div class="chat-box-header">
          <div class="chat-person" id="infoButton">
            <img class="profile-picture" src="{{ url_for('static', filename='pp.jpg') }}"/>
            <span class="person-name">Music Master</span>
            <div class="overflow"></div>
          </div>
          <div class="badge" style="display: none;">ALPHA</div>
        </div>
        <div class="chat-box-content" id="chatContentContainer">
          <div class="chat-content" id="chatContent">
            <div class="chat-text-bubble-container">
              <div class="chat-text-bubble">
                <div class="chat-text" id="temp">În stație la Lizeanu 🚋<br>Am văzut trecând o blondă ca după ultima modă 🥵</div>
              </div>
              <div class="song-info">Damian & The Brothers x Smiley - În stație la Lizeanu</div>
            </div>
          </div>
        </div>
        <div class="chat-box-send-bar">
          <input type="text" id="input"/>
          <button class="send-button" id="sendButton">Send</button>
        </div>
      </div>
      <div class="chat-box-inner over" id="infoScreen">
        <div class="chat-box-header">
          <button id="infoCloseButton" class="icon">close</button>
        </div>
        <div class="chat-box-content">
          <div class="chat-person big">
            <img class="profile-picture" src="{{ url_for('static', filename='pp.jpg') }}"/>
            <span class="person-name">Music Master</span>
            <div class="overflow"></div>
          </div>
          <p class="app-info">v0.8 ALPHA<br>Developed by Haginus</p>
        </div>
      </div>
    </div>
  </body>
</html>
```
### main_page.js
În acest șablon este încărcat scriptul JavaScript `main_page.js` care se ocupă de interacțiunile pe care utilizatorul le poate avea.

După scrierea mesajului, la apăsarea tastei enter sau la clicul pe butonul „Send”, va rula o cerere AJAX de tip POST, ce trimite un JSON cu mesajul utilizatorului spre `/lyrics`, rută manageriată de altă Flask, care va trimite mai departe cerea către `IndexService`, ce va întoarce un răspuns tot în format JSON.

```JS
function getCompletion(text) {
    if(text == '') return;
    var container = document.getElementById('chatContent');
    var scroller = document.getElementById('chatContentContainer');
    container.innerHTML += generate_bubble_sent(text)
    scroller.scrollTop = scroller.scrollHeight;
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
            console.log(this)
            container.innerHTML += generate_bubble(this.response);
            scroller.scrollTop = scroller.scrollHeight;
        }
    };
    xhttp.open("POST", "lyrics", true);
    xhttp.setRequestHeader("Content-Type", "application/json");
    xhttp.send(JSON.stringify({query: text}));
}
```

La recepția răspunsului, se va rula funcția `generate_bubble`, care va parsa JSON-ul și va injecta în DOM rezultatul. Acesta poate fi fie pozitiv, în acest caz fiind afișată continuarea, sau negativ, caz în care este afișat mesajul „Cântec negăsit”.
```JS
function generate_bubble(res) {
    data = JSON.parse(res);
    var lyrics = '';
    if(data.found) {
        lyrics = data.response.text.replace(/\n/g, "<br />");;
        info = '';
        for(i = 0; i < data.song.artists.length; i++) {
            info += data.song.artists[i];
            if(i < data.song.artists.length - 1)
                info += ' x '
        }
        info += ' - ' + data.song.title;
    } else {
        lyrics = '❓❓❓'
        info = 'Cântec negăsit.'
    }
   ...
```

### Flask/Funcția get_lyrics()
Această funcție intermediază conexiunea între frond-end și back-end, apelând `IndexService.complete_lyrics` ce returnează rezultatul interogării utilizatorului.
```python
def get_lyrics():  # get query and take to complete_lyrics function
    res = index_service.complete_lyrics(request.get_json()['query'])
    return jsonify(res)
```

## Zona de administrare
Zona de administrare este protejată prin obligarea utilizatorului să se autentifice.
Sistemul de autentificare este deja implementat în Flask, prin variabila `session`.
Paginile din zona de administrare, cât și rutele de tip POST care așteaptă un format JSON redirecționează la pagina de login în cazul în care nu este autentificat.
```python
    if 'username' not in session: # protect against not logged in users
        return redirect(url_for('login'))
```

### Login
Pentru a accesa zona de administrare, un utilizator trebuie să se logheze. Pagina de login reprezintă un form HTML care colectează datele de logare și le trimite prin POST tot la ruta `/login`. În cazul cererii POST, se verifică dacă datele de autentificare sunt corecte, iar dacă autentificarea se realizează cu succes, se adaugă în variabila sesiune numele de utilizator (pentru verificări ulterioare), iar utilizatorul este redirecționat la lista cu piese, în zona de administrare.

```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    """
        Login for admin
    """
    if request.method == 'POST':
        if request.form['username'] == 'admin' and request.form['password'] == 'admin':
            session['username'] = request.form['username']
            return redirect(url_for('list_songs_render'))
        else:
            return redirect(url_for('login'))
    return render_template("login.html")
```

### Logout
La accesarea rutei `/logout`, se șterge din sesiune numele de utilizator, iar utilizatorul este redirecționat la pagina principală.
```python
@app.route('/logout')
def logout():
    session.pop('username', None)
    return redirect(url_for('main'))
```

### Pagina cu lista de piese
La accesarea rutei `/admin/songs` este afișată lista cu piese, putând fi realizate 3 acțiuni: ștergere, editare și adăugare piesă.
Pentru afișarea pieselor, se obține lista de piese apelând `IndexService.get_songs()` care este cedată în randarea șablonului `songs/list.html`.

```python
@app.route('/admin/songs/')
def list_songs_render():
    if 'username' not in session: # protect against not logged in users
        return redirect(url_for('login'))
    songs_dict = index_service.get_songs()
    return render_template("songs/list.html", songs=songs_dict)
```

În interiorul șablonului se realizează un for ce are rolul de a genera conținutul HTML pentru fiecare piesă.

```HTML
{%for key in songs%}
<tr>
    <td>{{songs[key].title}}</td>
    <td>{%for i in range(songs[key].artists|length)%} {{songs[key].artists[i]}}{%if i < songs[key].artists|length - 1%}, {%endif%} {%endfor%}</td>
    <td style="width: 90px">
        <a href="edit/{{key}}"><button class="icon">edit</button></a>
        <button data-key="{{key}}" data-title="{{songs[key].title}}" class="icon deleteSongButton">delete</button>
    </td>
</tr>
{%endfor%}
```
#### Ștergerea pieselor
La încărcarea paginii de listare a pieselor, se atașează un click listener la butoanele de ștergere din dreptul fiecărei piese. La apăsare, se obțin datele despre piesă (ID și titlu) atributele `data-key` și `data-title` ale elementului HTML corespunzător piesei și se afișează un mesaj de confirmare.
```JS
window.onload = function() {
        var submitButton = document.getElementsByClassName('deleteSongButton');
        for(i = 0; i < submitButton.length; i++)
        submitButton[i].addEventListener("click", function(event) {
            event.preventDefault();
            var title = event.target.getAttribute('data-title')
            var key = event.target.getAttribute('data-key')
            if(confirm('Ștergeți melodia "' + title + '"?')) {
                delete_song(key);
            }
        });
    }
```
### Editarea pieselor

Apăsând pe butonul de edit din dreptul unei piese sau pe butonul de adăugare piesă, utilizatorul este redirecționat la o pagină unde poate adăuga/modifica detaliile unei piese: Titlu, artiști, versuri.

Sintaxa versurilor este verificată cu ajutorul script-ului `syntaxChecker.js`, funcția `attachChecker`, care este apelată la încărcarea paginilor de adăugare/editare. Aceasta verifică dacă parantezele sunt bine închise/deschise notifică utilizatorul de erori și îl împiedică să salveze modificările până acesta nu corectează erorile.

```JS
function attachChecker(containerId, btnId) {
    var container = document.getElementById(containerId);
    if(container == null) {
        console.error("Could not attach checker.");
        return;
    }
    var input = container.getElementsByTagName('TEXTAREA')[0];
    var inputHelp = container.getElementsByClassName('input-help')[0];
    var submitButton = document.getElementById(btnId);
    chk();
    input.addEventListener("keyup", chk);
    var chk = function(event) {
        reg = /^((\[[^\[\]]*\])+\s*)+$/g
        if(input.value.match(reg) != null) {
            inputHelp.textContent = "Formatare corectă"
            inputHelp.style.color = '#757575';
            submitButton.disabled = false;
        } else {
            inputHelp.textContent = "Formatare incorectă!"
            inputHelp.style.color = '#C62828';
            submitButton.disabled = true;
        }
    });
}
```

#### Adăugarea unei piese
Adăugarea unei piese se face la ruta `/admin/songs/add`.

La completarea detaliilor unei noi piese și salvarea acesteia se va declanșa funcția `add_song` din `songEdit.js`, care va obține datele din câmpuri și va iniția un request POST către `/admin/songs/add`. La răspuns va afișa un mesaj în cazul succesului și va redirecționa utilizatorul către pagina de editare a noii piese create.
```JS
function add_song(req) {
    var submitButton = document.getElementById('submit');
    submitButton.disabled = true;
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
                var res = JSON.parse(this.response);
                if(res.success) {
                    createToast("Piesă salvată.", 3000);
                    setTimeout(function() {
                        window.location.replace(`${window.location.origin}/admin/songs/edit/${res.song_id}`);
                    }, 1000);
                }
            }
    };
    xhttp.open("POST", "/admin/songs/add", true);
    xhttp.setRequestHeader("Content-Type", "application/json");
    xhttp.send(JSON.stringify(req));
}```

Funcția Flask care obține datele din cerere și le dă mai departe către `IndexService`:
```python
@app.route('/admin/songs/add', methods=['POST'])
def add_song_request():
    if 'username' not in session:
        return redirect(url_for('login'))
    req = request.get_json()
    title = req['title']
    artists = req['artists']
    lyrics = req['lyrics']
    res = index_service.add_song(title, artists, lyrics)
    return jsonify(res)
```

#### Modificarea unei piese
Se face la ruta `/admin/songs/edit/<song_id>`.
La randarea paginii, Flask include în form un câmp hidden care păstrează ID-ul cântecului, pentru manipulare ulterioară în JavaScript:
```HTML
<form class="page-content">
    <input type="hidden" value="{{song.id}}" id="songId"/>
    ...
</form>
```

Înainte de randare, se verifică dacă ID-ul este valid și cântecul chiar există. De asemenea, se pregătește un string cu artiștii separați prin virgulă, așa cum se cere în instrucțiunile câmpului „artiști”.
```python
    ...
    song = index_service.get_song(song_id)  # try get the song
    if song is None:  # if there is not a song with this ID throw 404 error
        abort(404)
    artists = ''
    for index in range(len(song.artists)):  # artists separated by comma for input
        artists += song.artists[index]
        if index < len(song.artists) - 1:
            artists += ', '
    return render_template("songs/edit_song.html", song=song, artists=artists)
```