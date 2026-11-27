# Billetera virtual

Aplicación web de billetera virtual hecha con **Python y Flask** para la Tecnicatura Universitaria en Programación.

🔗 Demo: https://billetera-tup.vercel.app


## Funcionalidades
- Registro e inicio de sesión de usuarios, con contraseñas encriptadas con bcrypt y sesiones con Flask-Login
- Panel con el saldo en pesos y en dólares, y totales de movimientos
- Alta de tarjetas
- Transacciones y transferencias entre usuarios, con validación de montos
- Historial de movimientos y de transferencias
- Cotización del dólar (compra y venta) guardada en la base y actualizada por un script

## Tecnologías
- **Backend:** Python, Flask, Flask-Login, Flask-Bcrypt
- **Base de datos:** SQLAlchemy con migraciones de Alembic (Flask-Migrate). SQLite en local y PostgreSQL (Neon) en producción
- **Frontend:** plantillas Jinja2, HTML, CSS y JavaScript
- Configuración separada para desarrollo y producción, con variables de entorno y logging
- Desplegada en Vercel

## Cómo correrlo
```bash
git clone https://github.com/tittojoa21/billetera-TUP.git
cd billetera-TUP
python -m venv venv
venv\Scripts\activate        # en Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
flask db upgrade
flask run
```

## Estructura
```
app.py                 rutas y lógica de la aplicación
models.py              modelos: User, Card, Transaction, DollarRate
config.py              configuración por entorno
update_dollar_rate.py  actualización de la cotización del dólar
migrations/            migraciones de la base de datos
templates/  static/    vistas y estilos
```

## Autor
Joaquín Rodríguez Gala · [LinkedIn](https://www.linkedin.com/in/joaqu%C3%ADn-rodr%C3%ADguez-gala-2022a0279/)
