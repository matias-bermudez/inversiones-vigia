# inversiones-vigia

Repositorio auxiliar, sin datos. Solo contiene un workflow de GitHub Actions que, de lunes a viernes a las 19:30 de Uruguay, clona el repositorio privado `inversiones` con una llave de despliegue, corre `herramientas/vigilar_gatillos.py` (vigilancia de los gatillos del plan de inversión) y guarda el estado de los avisos en el repositorio privado.

Existe como repositorio público porque los minutos de Actions en repositorios públicos son gratis e ilimitados; en los privados dependen de la cuota mensual de la cuenta.
