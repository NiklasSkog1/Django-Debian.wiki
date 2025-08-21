# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen. Seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista.

![Tuotantoympäristön periaatekaavio](https://github.com/NiklasSkog1/Django-Debian/blob/main/docs/Pictures/DjagnoJ%C3%A4rjestelm%C3%A4kaavio2.png)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille, että lähiverkon ja langattoman verkon käyttäjille. Django- sovelluksen tietokantana on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo WebSocket-yhteyden Django-sovellukseen.