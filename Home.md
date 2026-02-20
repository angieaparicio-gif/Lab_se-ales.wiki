from github import Github
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import skew, kurtosis
import os

# ======================================
# 🔐 CONFIGURACIÓN
# ======================================

TOKEN = "TU_TOKEN_AQUI"
REPO_NAME = "TU_USUARIO/TU_REPOSITORIO"

# ======================================
# 📂 FUNCIONES
# ======================================

def abrir_archivo(nombre_arch, dtype=np.int16):
    with open(nombre_arch, 'rb') as f:
        datos = np.fromfile(f, dtype=dtype)
    return datos

def abrir_archivo_txt(nombre_arch):
    try:
        datos = np.loadtxt(nombre_arch)
    except:
        datos = np.genfromtxt(nombre_arch, skip_header=1)
    if len(datos.shape) > 1:
        datos = datos[:, -1]
    return datos

def calcular_snr(signal_original, signal_ruidosa):
    potencia_signal = np.mean(signal_original**2)
    potencia_ruido = np.mean((signal_original - signal_ruidosa)**2)
    return 10 * np.log10(potencia_signal / potencia_ruido)

# ======================================
# 📊 ANÁLISIS
# ======================================

datos_obtenidos = abrir_archivo('rec_1.dat')
signal = datos_obtenidos.astype(float)

media = np.mean(signal)
disp = np.std(signal, ddof=1)
cv = np.abs((disp / media) * 100)
asim = skew(signal, bias=False)
curt = kurtosis(signal, bias=False)

datos_txt = abrir_archivo_txt('senal.txt')
signal_txt = datos_txt.astype(float)

media_txt = np.mean(signal_txt)
disp_txt = np.std(signal_txt, ddof=1)
cv_txt = np.abs((disp_txt / media_txt) * 100)
asim_txt = skew(signal_txt, bias=False)
curt_txt = kurtosis(signal_txt, bias=False)

# ======================================
# 🎨 GUARDAR IMÁGENES
# ======================================

os.makedirs("wiki_imgs", exist_ok=True)

plt.figure(figsize=(12,6))
plt.plot(signal, linewidth=0.5)
plt.title("ECG - rec_1.dat")
plt.grid()
plt.savefig("wiki_imgs/ecg_dat.png")
plt.close()

plt.figure(figsize=(10,6))
plt.hist(signal, bins=50, density=True)
plt.title("Histograma - rec_1.dat")
plt.axvline(media)
plt.savefig("wiki_imgs/hist_dat.png")
plt.close()

plt.figure(figsize=(12,6))
plt.plot(signal_txt, linewidth=0.5)
plt.title("Señal - senal.txt")
plt.grid()
plt.savefig("wiki_imgs/senal_txt.png")
plt.close()

# ======================================
# 📝 CREAR CONTENIDO MARKDOWN
# ======================================

contenido_wiki = f"""
# 📊 Laboratorio 1 - Análisis Estadístico de Señales

## 📌 Archivo rec_1.dat

- Media: {media:.4f}
- Desviación estándar: {disp:.4f}
- Coeficiente de variación: {cv:.4f} %
- Asimetría: {asim:.4f}
- Curtosis: {curt:.4f}

![ECG](ecg_dat.png)

![Histograma](hist_dat.png)

---

## 📌 Archivo senal.txt

- Media: {media_txt:.4f}
- Desviación estándar: {disp_txt:.4f}
- Coeficiente de variación: {cv_txt:.4f} %
- Asimetría: {asim_txt:.4f}
- Curtosis: {curt_txt:.4f}

![Señal TXT](senal_txt.png)

---

## 📐 Relación Señal-Ruido

La SNR fue calculada como:

SNR = 10 log10 (Potencia señal / Potencia ruido)

---

## 👨‍💻 Autor
Ingeniería Biomédica
"""

# ======================================
# 🚀 SUBIR A GITHUB WIKI
# ======================================

g = Github(TOKEN)
wiki_repo = g.get_repo(REPO_NAME + ".wiki")

# Subir imágenes
for file in os.listdir("wiki_imgs"):
    with open(f"wiki_imgs/{file}", "rb") as f:
        content = f.read()
    try:
        wiki_repo.create_file(file, "Subiendo imagen", content)
    except:
        existing = wiki_repo.get_contents(file)
        wiki_repo.update_file(file, "Actualizando imagen", content, existing.sha)

# Subir Home.md
try:
    wiki_repo.create_file("Home.md", "Actualizando Wiki", contenido_wiki)
    print("✅ Wiki creada correctamente")
except:
    existing = wiki_repo.get_contents("Home.md")
    wiki_repo.update_file("Home.md", "Actualizando Wiki", contenido_wiki, existing.sha)
    print("✅ Wiki actualizada correctamente")