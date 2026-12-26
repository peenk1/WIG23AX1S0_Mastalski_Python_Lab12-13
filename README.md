# Django Girls Blog (Lab 12&13)

Aplikacja bloga wykonana w Pythonie (3.14) i Django (6.1) na podstawie tutorialu Django Girls.

## Uruchomienie lokalne

1. Utwórz i aktywuj wirtualne środowisko:
   ```bash
   python -m venv myvenv
   # Windows (PowerShell):
   myvenv\Scripts\Activate.ps1
   # macOS / Linux:
   source myvenv/bin/activate
   ```
2. Zainstaluj zależności:
   ```bash
   pip install -r requirements.txt
   ```
3. Wykonaj migracje i utwórz konto administratora:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```
4. Uruchom serwer developerski:
   ```bash
   python manage.py runserver
   ```
5. Otwórz aplikację pod adresem `[http://127.0.0.1:8000/](http://127.0.0.1:8000/)` (panel admina: `/admin/`).