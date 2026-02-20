## LABORATORIO PROCESAMIENTO DIGITAL DE SEÑALES #1
1. Librerías implementadas:
  
  import matplotlib.pyplot as plt

  import numpy as np

  from scipy.stats import skew, kurtosis
2. Creación de funciones que permiten la apertura de los archivos de physionet, y el archivo .txt

## Función que permite abrir archivo de physionet

def abrir_archivo(nombre_arch, dtype=np.int16):

    with open(nombre_arch, 'rb') as f:

        datos = np.fromfile(f, dtype=dtype)

    return datos

##Función que permite abrir el archivo .txt

def abrir_archivo_txt(nombre_arch):

    try:

        datos = np.loadtxt(nombre_arch)

    except:

        datos = np.genfromtxt(nombre_arch, skip_header=1)

    if len(datos.shape) > 1:

        datos = datos[:, -1]

    return datos