<div align="center">

<img src="docs/assets/banner.svg" alt="Ristorante Marocchino — full-stack Django website" width="100%"/>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Django%205-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django 5"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/> <img src="https://img.shields.io/badge/Bootstrap%205-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>

<a href="#overview"><b>Overview</b></a> · <a href="#features"><b>Features</b></a> · <a href="#architecture"><b>Architecture</b></a> · <a href="#getting-started"><b>Getting started</b></a> · <a href="#routes"><b>Routes</b></a>

</div>

**A full-stack restaurant website built with Django: the menu comes from the database, the order summary is built in the browser, and the AJAX contact form is backed by the Django admin.**

<p align="center">
  <img src="docs/assets/demo.gif" width="100%" alt="Demo: choosing dishes, order summary, contact form sent with AJAX"/>
  <br/><sub>Recorded from the running app: menu → quantities → order summary → AJAX contact form.</sub>
</p>

---

## Overview

This project was built for the *Internet, Web & Cloud* university course. It shows how a Django back end that manages data fits together with a lightweight JavaScript and Bootstrap front end:

- **Back end (Django):** models, ORM, media uploads, CSRF-protected endpoints and the built-in admin as a back office.
- **Front end (JS + Bootstrap):** a responsive menu, quantity selection, a live order summary, and form submission with `fetch` without reloading the page.

## Features

| | Feature | How it works |
|---|---|---|
| 🥘 | **Dynamic menu** | `Dish` records (name, description, price, image) are read through the ORM and rendered as Bootstrap cards. |
| 🧮 | **Order summary** | Clicking *Ordina Subito* collects the selected quantities and opens a confirmation pop-up in the browser. |
| ✉️ | **AJAX contact form** | `POST /contattaci/` with a CSRF token. The view saves a `ContactMessage` and returns JSON, and the page shows the result with SweetAlert2. |
| 🛠️ | **Admin back office** | Staff manage dishes and images in `/admin/`. Contact messages are **read-only**: they cannot be added, edited or deleted from the admin, and they are listed newest first. |
| 🖼️ | **Media handling** | Dish images are uploaded through `ImageField` (Pillow) into `media/dishes/`. |

<table>
<tr>
<td width="50%"><img src="docs/screenshots/order-summary.png" alt="Order summary"></td>
<td width="50%"><img src="docs/screenshots/contact.png" alt="Contact form"></td>
</tr>
<tr>
<td align="center"><sub>Order summary pop-up</sub></td>
<td align="center"><sub>Contact form (AJAX + CSRF)</sub></td>
</tr>
</table>

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>Bootstrap + JS] -- GET / --> V1[dishes view]
    V1 -- ORM --> DB[(SQLite)]
    V1 -- template + JSON --> B
    B -- "fetch POST /contattaci/<br/>(CSRF token)" --> V2[contattaci view]
    V2 -- save ContactMessage --> DB
    V2 -- "{success: true}" --> B
    A[Django Admin] -- manage Dish / read messages --> DB
```

## Data model

```python
class Dish(models.Model):
    name = models.CharField(...)
    description = models.TextField()
    price = models.DecimalField(...)
    image = models.ImageField(upload_to="dishes/")

class ContactMessage(models.Model):
    name = models.CharField(...)
    email = models.EmailField()
    message = models.TextField()
    timestamp = models.DateTimeField(auto_now_add=True)
```

## Project structure

```
fullstack_restaurante/
├── fullstack_restaurante/   # settings, root URLs, WSGI/ASGI
├── dishes/                  # app: models, views, admin, urls
│   ├── templates/dishes/    # dishes.html, contattaci.html
│   └── static/dishes/       # logo
├── media/dishes/            # uploaded dish images
├── docs/screenshots/
├── manage.py
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/Yaselam97/fullstack_restaurante.git
cd fullstack_restaurante

python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python manage.py migrate
python manage.py createsuperuser    # to use /admin/
python manage.py runserver
```

Then open:
- **Menu:** http://127.0.0.1:8000/
- **Admin:** http://127.0.0.1:8000/admin/

## Routes

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Menu page, with the dishes loaded from the database |
| `GET` | `/contattaci/` | Contact page |
| `POST` | `/contattaci/` | Saves a message and returns `{"success": true}` |
| — | `/admin/` | Django admin |

## Roadmap

- [ ] Save orders on the server (`Order` / `OrderItem` models) instead of only confirming them in the browser
- [ ] Read `SECRET_KEY` and `DEBUG` from environment variables for deployment
- [ ] Tests for the views and models
- [ ] Docker setup

## Image credits

- *Moroccan mint tea served in a metal teapot with glass and tray*, by الحمازي, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Moroccan_mint_tea_served_in_a_metal_teapot_with_glass_and_tray.jpg), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0). The image is cropped.

## Author

**Yassine El Amrati**: Full Stack Developer (C# · .NET · Python)

[![GitHub](https://img.shields.io/badge/GitHub-Yaselam97-181717?logo=github)](https://github.com/Yaselam97)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yassine--el--amrati-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yassine-el-amrati/)
