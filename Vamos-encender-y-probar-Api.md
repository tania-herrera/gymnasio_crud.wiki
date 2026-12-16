DB_HOST= uv run python manage.py shell -c "from api.models import Company, Venue; c, _ = Company.objects.get_or_create(tax_id='A12345674', defaults={'name': 'Gym Demo', 'province': '28'}); v, _ = Venue.objects.get_or_create(company_id=c, defaults={'name': 'Sede Centro', 'province': '28'}); print('company_id =', c.pk, '| venue_id =', v.pk)"
Se queda guardada en tu ordenador y no tendrás que repetirla mientras uses esta base. Si mañana la demo se hace en otro ordenador, allí también hará falta crear una sede.
Dime si te sale venue_id = 1.
si ya sale
¡Genial! Ya tienes todo listo para ensayar ✅
1. Enciende la API, en esa misma terminal:
bash
DB_HOST= uv run python manage.py runserver
Déjala abierta y entra en http://127.0.0.1:8000/api/docs
