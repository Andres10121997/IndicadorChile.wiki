# Comandos
## `Docker`
### `Docker Compose`
#### Comandos de ciclo de vida.
1. Inicia todos los servicios definidos en el archivo `YAML` en segundo plano (modo `detached`):
```yaml
docker compose up -d
```

2. Reconstruye las imágenes obligatoriamente y luego levanta los contenedores en segundo plano:
```yaml
docker compose up --build -d
```

3. Detiene y elimina los contenedores, las redes y (por defecto) los volúmenes asociados:
```yaml
docker compose down
```

4. Detiene los contenedores en ejecución sin eliminarlos del sistema:
```yaml
docker compose stop
```

5. Vuelve a arrancar los contenedores que se encontraban detenidos:
```yaml
docker compose start
```

6. Reinicia todos los servicios de la aplicación:
```yaml
docker compose restart
```

#### Monitoreo y diagnóstico
1. Muestra el estado actual y los puertos de los contenedores gestionados por `Compose`:
```yaml
docker compose ps
```

2. Muestra en tiempo real los registros (`logs`) de todos los servicios:
```yaml
docker compose logs -f
```

3. Muestra los `logs` en vivo únicamente del servicio especificado:
```yaml
docker compose logs -f <nombre_servicio>
```

4. Muestra los procesos que se están ejecutando dentro de cada contenedor:
```yaml
docker compose top
```