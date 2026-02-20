## LABORATORIO PROCESAMIENTO DIGITAL DE SEÑALES #1
1. Librerías implementadas:

  ```
  import matplotlib.pyplot as plt

  import numpy as np

  from scipy.stats import skew, kurtosis
 ```

2. Creación de funciones que permiten la apertura de los archivos de physionet, y el archivo .txt

## Physionet

  ```
    def abrir_archivo(nombre_arch, dtype=np.int16):

    with open(nombre_arch, 'rb') as f:

        datos = np.fromfile(f, dtype=dtype)

    return datos
   ```

## .txt

   ```
    def abrir_archivo_txt(nombre_arch):

    try:

        datos = np.loadtxt(nombre_arch)

    except:

        datos = np.genfromtxt(nombre_arch, skip_header=1)

    if len(datos.shape) > 1:

        datos = datos[:, -1]

    return datos
   ```

## Definición de variables para el cálculo manueal de valores estadísticos

   ```
   media_manual = 0

   N = 0

   resta_cuadrada = 0

   resta_cubica = 0

   resta_4 = 0

   datos_obtenidos = abrir_archivo('rec_1.dat')

   signal = datos_obtenidos.astype(float)

   for m in signal:

       media_manual += m

       N += 1

   media_manual = media_manual / N

   for n in signal:

       resta = n - media_manual

       resta_cuadrada += resta**2

       resta_cubica += resta**3

       resta_4 += resta**4

   dispersion_man = np.sqrt((1/(N-1))*resta_cuadrada)

   coe_variacion_man = np.abs((dispersion_man/media_manual) * 100)

   asim_man = ((1/N)*resta_cubica) / (dispersion_man**3)

   curtosis_man = (((1/N)*resta_4)/(dispersion_man**4)) - 3
  ```

## Funciones de Phyton para el cálculo de los estadísticos
   ```
   media = np.mean(datos_obtenidos)

   disp = np.std(datos_obtenidos, ddof=1)

   coe_variacion = np.abs((disp / media)*100)

   asim = skew(datos_obtenidos, bias=False)

   curtosis = kurtosis(datos_obtenidos, bias=False)

   Cv_inverso = 1 / (coe_variacion / 100)

   SNR = 20*np.log10(Cv_inverso)
   ```