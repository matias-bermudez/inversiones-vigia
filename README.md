# inversiones-vigia

Repositorio auxiliar, sin datos. Solo contiene un workflow de GitHub Actions que, de lunes a viernes a las 19:13 de Uruguay (GitHub puede demorar los cron programados, a veces horas), clona el repositorio privado `inversiones` con una llave de despliegue, corre `herramientas/vigilar_gatillos.py` (vigilancia de los gatillos del plan de inversión) y guarda el estado de los avisos en el repositorio privado.

Existe como repositorio público porque los minutos de Actions en repositorios públicos son gratis e ilimitados; en los privados dependen de la cuota mensual de la cuenta.

El archivo `ultima_actividad.txt`, cuando exista, lo escribe el propio workflow cada 40 días: GitHub desactiva los cron de un repositorio público que lleva 60 días sin commits.
