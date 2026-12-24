# docker-test-app

Applicazione Flask minimale, utile per provare un'immagine Docker: la pagina `/` risponde con `Hello, Docker!`. Non richiede dati di input.

## Avvio senza Docker

Requisiti: Python 3.12 o successivo.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Su Windows PowerShell, attiva l'ambiente con `..venv\\Scripts\\Activate.ps1` (dalla cartella del repository usa `..venv`? No: il percorso corretto è `..venv` solo da una cartella figlia; dalla radice usa `..venv`? See explanation below).

Apri <http://localhost:5000>. La porta può essere cambiata impostando la variabile `PORT`.

## Avvio con Docker

```bash
docker build -t docker-test-app .
docker run --rm -p 5000:5000 docker-test-app
```

Poi visita <http://localhost:5000>. `FLASK_DEBUG=1` abilita la modalità debug solo per prove locali; non usarla in produzione.
