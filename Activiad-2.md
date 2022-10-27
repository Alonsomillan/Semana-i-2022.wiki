# Actividad 2

### En esta actividad se configuro una base de datos en FireBase para que recolectara los datos que se obtuvieron en la actividad previa con python.

### Primero creamos y configuramos la base de datos para que se pueda acceder por correo.
![f1](https://user-images.githubusercontent.com/75091603/198362249-92444894-e15b-4644-8dcb-049b1c952849.png)

### Después configuramos que solo se pueda acceder por correo.
![f4](https://user-images.githubusercontent.com/75091603/198362254-3afddf3b-da7c-48df-9cf7-2cf46bbe47a3.png)

### Establecemos ciertas reglas
![f2](https://user-images.githubusercontent.com/75091603/198362251-db44a925-57bc-44e3-9441-84d8a93b7a7d.png)

### Importamos las librerías necesarias
```python
from random import randint
import time
import psutil
import pyrebase
```

### Establecemos las credenciales para que se configure con nuestra base de datos
```python
config = {
"apiKey": "AIzaSyD2hVFHxx6T6M-T9RpgrLSqJFySTg6D7gA",

  "authDomain": "esp32-alonso.firebaseapp.com",

  "databaseURL": "https://esp32-alonso-default-rtdb.firebaseio.com",

  "projectId": "esp32-alonso",

  "storageBucket": "esp32-alonso.appspot.com",

  "messagingSenderId": "950513851689",

  "appId": "1:950513851689:web:fa4cb47824acba2c3ceb38"
}
```
### Creamos la autenticacion y accedemos a la base de datos
```python
#create authetication
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
```

### Creamos la función para ver cual es la aplicación que mas consume
```python
#Funcion para ver cual es la que mas consume
def getListOfProcessSortedByMemory():
    '''
    Get list of running process sorted by Memory Usage
    '''
    listOfProcObjects = []
    # Iterate over the list
    for proc in psutil.process_iter():
       try:
           # Fetch process details as dict
           pinfo = proc.as_dict(attrs=['pid', 'name', 'username'])
           pinfo['vms'] = proc.memory_info().vms / (1024 * 1024)
           # Append dict to list
           listOfProcObjects.append(pinfo)
       except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
           pass
    # Sort list of dict by key vms i.e. memory usage
    listOfProcObjects = sorted(listOfProcObjects, key=lambda procObj: procObj['vms'], reverse=True)
    return listOfProcObjects
```

### Creamos un while en el que se van a crear las variables en las que se midieron en la primera actividad y se configuran para tener un correcto formato
y después se envían a la base de datos cada 2 min.

```python
while True:
    listOfRunningProcess = getListOfProcessSortedByMemory()

    frec  = str(psutil.cpu_freq())
    frecc  = frec[17:23]

    memo = str(psutil.virtual_memory())
    memo = memo.split(",")
    memo = memo[2].split("=")

    pro = str(listOfRunningProcess[0])
    pro = pro.split(":") 
    pro = pro[3].split("'") 

    print(frecc)
    print (memo[1])
    print(pro[1])

    data = {"frec": frecc, "nuc":psutil.cpu_count(), "uso": psutil.cpu_percent(4), "mem": memo[1], "prog":pro[1] }

    db.child("users").child("alonso").push(data)
    
    print("Data added to real time database ")
    
    time.sleep(120)
```

### Al finalizar poder observar que recibimos los datos propios y de los compañeros
#
![f3](https://user-images.githubusercontent.com/75091603/198362252-17b289e3-c3fe-4794-8db5-b043cadf8668.png)



 

