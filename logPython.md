## Exécuter un script python en java

## Prérequis
- python3

## Paramètres minimales du fichier de log
1. nom de l'utilisateur
2. nom de la simulation
3. autres paramètres du programme

## Code java
Vous devez écrire le code suivant pour exécuter un script python en local.
```
 public static void executeScript(String user, String simulation, String nameScript) {
        var p = System.getProperty("user.dir") + System.getProperty("file.separator")+ "scripts" + System.getProperty("file.separator") + "test.py";
        var  builder = new ProcessBuilder("python3", Path.of(p).toString(), user, simulation, "10");

        try {
            var process = builder.start();
        } catch (IOException e) {
            throw new RuntimeException();
        }
    }
```
## Stockage des logs
- Les logs seront stockés en local sur le serveur dans le répertoire scripts/nomUtilisateur.
- Le format du log sera **nomSimulation_yyyyMMddHHmmss.log**.
- Pour récupérer tous les logs,il faut mettre le **level = LOGGING.DEBUG**.

## Template log code python
```python
import sys
import os
#import osmnx as ox
import logging
from datetime import datetime

# sys.argv[1] : user
# sys.argv[2] : simulation

# Build the directory of log
os.makedirs( "scripts/" + sys.argv[1], exist_ok=True)
# Format de la date
DATE_FORMAT = datetime.now().strftime("%Y%m%d%H%M%S")
# Fichier de log
LOG_FILENAME = os.getcwd()+ "/scripts/" + sys.argv[1] + "/" + sys.argv[2] + "_" + DATE_FORMAT + ".log";
logging.basicConfig(level = Logging.DEBUG
    filename=LOG_FILENAME,
    filemode="a",
    format='%(asctime)s - %(levelname)s - %(message)s')
logging.info("Commencement")

logging.debug("La fonction commence")
num = float(sys.argv[3])
result = num + 10
logging.debug("Change value")

a = 5
b = 0
try:
    x = a / b
except Exception as e:
    logging.error("Exception", exc_info=True)

```
## Exemple du fichier de log
![image](https://user-images.githubusercontent.com/58255353/217589016-e71c8e5b-898e-4a25-90c1-a9ab6d608bf0.png)
```bash
2023-02-08 17:30:07,191 - INFO - Commencement
2023-02-08 17:30:07,191 - DEBUG - La fonction commence
2023-02-08 17:30:07,191 - DEBUG - Change value
2023-02-08 17:30:07,191 - ERROR - Exception
Traceback (most recent call last):
  File "/home/jeremy/Documents/ETUDE/ESIPE/INFO3/LastProject/AUTOROUTE/Goraphe/scripts/test.py", line 30, in <module>
    x = a / b
ZeroDivisionError: division by zero
```
