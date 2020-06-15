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