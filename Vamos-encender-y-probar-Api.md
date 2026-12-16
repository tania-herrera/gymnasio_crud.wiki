# Arraque 

1.  Abre la terminal en la carpeta del proyecto y entra en ``gym``:
```
cd gym
```

2.  Crea la sede, o comprueba que ya existe:
```
DB_HOST= uv run python manage.py shell -c "from api.models import Company, Venue; c, _ = Company.objects.get_or_create(tax_id='A12345674', defaults={'name': 'Gym Demo', 'province': '28'}); v, _ = Venue.objects.get_or_create(company_id=c, defaults={'name': 'Sede Centro', 'province': '28'}); print('company_id =', c.pk, '| venue_id =', v.pk)"
```

Debe salir ``company_id = 1 | venue_id = 1``. Si venue_id es otro número, usa ese en los pasos 3 y 4. Puedes repetir la orden: no crea otra sede.

3.  Enciende la API en esa misma terminal:
```
DB_HOST= uv run python manage.py runserver
```
4.  Deja la terminal abierta y entra en http://127.0.0.1:8000/api/docs

# Para probar: 

La sede se queda guardada en ese ordenador. Si la demo se hace en otro, hay que crearla también allí.

## Autenticación de usuario

### Registrar usuario

1.  Crear la cuenta. ``POST /api/auth/register`` con los datos de Marta. Sale ``200`` y un token. “Primero, Marta crea su cuenta con sus datos.”

```
{
  "username": "marta_demo",
  "email": "marta@example.com",
  "password": "Demo1234!",
  "person": {
    "dni_nie": "11111111H",
    "first_name": "Marta",
    "last_name": "Demo",
    "date_of_birth": "1998-03-15"
  }
}
```

### Inicio de sesion de usuario

2.  Identificarse. Pega el token en Authorize. “Sin este pase no se puede ver ni tocar a los socios.”


## Socios

3.  Hacerla socia. ``POST /api/members/`` con el DNI y la sede. Sale 201. “Como ya tiene cuenta, basta con el DNI y la sede.”

4.  Repetir el alta. Pulsa Execute otra vez. Sale 200 con el mismo id. “Si alguien pulsa dos veces, no se duplica.”

5.  Consultar. ``GET /api/members/by-dni/{dni}`` con 11111111-h. Sale ``200``. “La encuentra aunque escriba el DNI con guion y en minúscula.”

6.  Modificar. ``PATCH /api/members/{id}`` con el teléfono y el id del paso 3. Sale ``200``. “Cambio solo el teléfono; lo demás no se toca.”

7.  Filtrar. ``GET /api/members/`` con mar en ``first_name``. Sale ``200`` y "count": 1. “Hay una socia cuyo nombre contiene esas letras.”

8.  Enseñar un error. ``POST /api/members/`` con la sede ``99``. Sale ``400``. “Si la sede no existe, la API avisa y no guarda nada.”

En el paso 7, la lista muestra números y no el nombre. Si te preguntan: “Son los identificadores; la ficha completa está en la consulta anterior.”
Datos del paso 1:

Datos de los pasos 3 y 4:
```
{"dni_nie": "11111111H", "venue_id": 1}
```

Datos del paso 6:
```
{"phone": "600111222"}
```

Datos del paso 8:
```
{"dni_nie": "11111111H", "venue_id": 99}
```