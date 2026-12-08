Al utilizar el proyecto hay que crear el directorio venv con :
``` bash
python -m venv venv
```
Activar el entorno virtual:
```bash
venv\Scripts\activate
```
Despues hay que instalar las dependencias con :
```bash
pip install -r requirements.txt
```

Siempre que se instalen nuevas dependencias hay que actualizar el archivo requirements.txt con:
```bash
pip freeze > requirements.txt
```
