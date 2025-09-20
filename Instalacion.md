# 馃摜 Instalaci贸n - DataConta

Gu铆a completa de instalaci贸n de DataConta en diferentes sistemas operativos.

## 馃搵 Prerrequisitos

### 馃悕 **Python**
- **Versi贸n requerida**: Python 3.7+ (Recomendado: 3.11+)
- **Verificar instalaci贸n**: 
  ```bash
  python --version
  # o
  python3 --version
  ```

### 馃摝 **Gestor de Paquetes**
- **pip** debe estar instalado y actualizado
- **Verificar**: 
  ```bash
  pip --version
  ```
- **Actualizar pip**: 
  ```bash
  python -m pip install --upgrade pip
  ```

### 馃寪 **Conectividad**
- Acceso a internet para descargar dependencias
- Acceso a **API de Siigo** (credenciales v谩lidas)
- Puertos de red disponibles para requests HTTPS

### 馃捇 **Requisitos del Sistema**

#### **Windows**
- Windows 10 o superior
- PowerShell 5.1+ o Command Prompt
- 4GB RAM m铆nimo (8GB recomendado)

#### **macOS**
- macOS 10.14 Mojave o superior
- Terminal o iTerm2
- 4GB RAM m铆nimo (8GB recomendado)

#### **Linux**
- Ubuntu 18.04+, CentOS 7+, o distribuci贸n equivalente
- Bash shell
- 2GB RAM m铆nimo (4GB recomendado)

## 馃殌 Instalaci贸n Paso a Paso

### 馃摜 **Paso 1: Obtener el C贸digo**

#### **Desde GitHub**
```bash
git clone <url-repositorio>
cd dataconta
```

#### **Descarga Directa**
1. Descargar ZIP desde GitHub
2. Extraer archivo
3. Abrir terminal en la carpeta extra铆da

### 馃悕 **Paso 2: Configurar Entorno Virtual (Recomendado)**

#### **Windows**
```bash
# Crear entorno virtual
python -m venv .venv

# Activar entorno
.venv\Scripts\activate

# Verificar activaci贸n
where python
```

#### **macOS/Linux**
```bash
# Crear entorno virtual
python3 -m venv .venv

# Activar entorno
source .venv/bin/activate

# Verificar activaci贸n
which python
```

### 馃摝 **Paso 3: Instalar Dependencias**

#### **Instalaci贸n B谩sica**
```bash
pip install -r requirements.txt
```

#### **Instalaci贸n para Desarrollo**
```bash
pip install -r requirements-dev.txt
```

#### **Instalaci贸n Manual (si falla requirements.txt)**
```bash
# Dependencias core
pip install requests>=2.31.0
pip install python-dotenv>=1.0.0
pip install pandas>=2.0.0

# Interfaz gr谩fica
pip install PySide6>=6.7.0

# Exportaci贸n Excel
pip install openpyxl>=3.1.0
```

### 鈿欙笍 **Paso 4: Configurar Variables de Entorno**

#### **Crear archivo .env**
```bash
# Copiar plantilla
cp .env.template .env

# Windows
copy .env.template .env
```

#### **Configurar credenciales**
Editar `.env` con sus datos:
```env
# === API DE SIIGO ===
SIIGO_API_URL=https://api.siigo.com
SIIGO_USERNAME=su_usuario@empresa.com
SIIGO_ACCESS_KEY=su_clave_de_acceso

# === SISTEMA DE LICENCIAS ===
LICENSE_TYPE=FREE              # FREE, PROFESSIONAL, ENTERPRISE
LICENSE_KEY=                   # Opcional para FREE

# === CONFIGURACI脫N DE LA APLICACI脫N ===
APP_NAME=DataConta
APP_VERSION=3.0.0
ENVIRONMENT=production

# === LOGGING ===
LOG_LEVEL=INFO
LOG_FILE=app.log
```

### 馃И **Paso 5: Verificar Instalaci贸n**

#### **Test B谩sico**
```bash
python -c "
import sys
print(f'鉁?Python: {sys.version}')

try:
    import requests, dotenv, pandas
    print('鉁?Dependencias core: OK')
except ImportError as e:
    print(f'鉂?Error core: {e}')

try:
    import PySide6
    print('鉁?PySide6 (GUI): OK')
except ImportError:
    print('鈿狅笍  PySide6 no disponible (solo CLI)')
"
```

#### **Test de Conectividad**
```bash
python -c "
from src.infrastructure.adapters.siigo_api_adapter import SiigoAPIAdapter
import os
from dotenv import load_dotenv

load_dotenv()
username = os.getenv('SIIGO_USERNAME')
access_key = os.getenv('SIIGO_ACCESS_KEY')

if username and access_key:
    adapter = SiigoAPIAdapter(username, access_key)
    if adapter.test_connection():
        print('鉁?Conexi贸n API Siigo: OK')
    else:
        print('鉂?Error conexi贸n API Siigo')
else:
    print('鈿狅笍  Credenciales no configuradas')
"
```

## 馃殾 Primer Uso

### 馃枼锔?**Interfaz Gr谩fica (PROFESSIONAL+)**
```bash
python dataconta.py
```
- La ventana se abrir谩 maximizada autom谩ticamente
- Status de licencia visible en la barra superior
- Men煤s din谩micos seg煤n tipo de licencia

### 鈱笍 **Interfaz CLI (Todas las licencias)**
```bash
python main_hexagonal.py
```
- Men煤 interactivo con opciones seg煤n licencia
- Validaci贸n autom谩tica de permisos
- Funciones adaptadas a l铆mites de licencia

### 馃攳 **Verificar Estado**
1. **Verificar API Siigo** (opci贸n 2 en CLI)
2. **Consultar algunas facturas** (opci贸n 1 en CLI)
3. **Ver informaci贸n de licencia** (opci贸n 8 en CLI)

## 鉂?Soluci贸n de Problemas Comunes

### 馃悕 **Error: Python no encontrado**
```
'python' no se reconoce como comando
```
**Soluci贸n Windows:**
1. Instalar Python desde [python.org](https://python.org)
2. 鉁?Marcar "Add Python to PATH" durante instalaci贸n
3. Reiniciar terminal

**Soluci贸n macOS:**
```bash
# Instalar con Homebrew
brew install python3

# O usar python3 en lugar de python
python3 --version
```

### 馃摝 **Error: pip no encontrado**
```
'pip' no se reconoce como comando
```
**Soluci贸n:**
```bash
# Reinstalar pip
python -m ensurepip --upgrade

# O usar m贸dulo pip
python -m pip --version
```

### 馃枼锔?**Error: PySide6 no se instala**
```
ERROR: Failed building wheel for PySide6
```
**Soluciones:**
```bash
# Opci贸n 1: Actualizar pip y setuptools
python -m pip install --upgrade pip setuptools wheel

# Opci贸n 2: Versi贸n espec铆fica
pip install PySide6==6.7.0

# Opci贸n 3: Pre-compiled wheel
pip install --only-binary=all PySide6

# Opci贸n 4: Usar conda (si disponible)
conda install -c conda-forge pyside6
```

### 馃寪 **Error: No se conecta a API Siigo**
```
ERROR: Authentication failed with Siigo API
```
**Verificaciones:**
1. **Credenciales correctas** en `.env`
2. **Conectividad internet**: `ping api.siigo.com`
3. **Firewall/Proxy**: Permitir conexiones HTTPS
4. **Revisar logs**: `cat app.log | tail -20`

### 馃攼 **Error: Variables de entorno no se cargan**
```
SIIGO_USERNAME not found
```
**Soluci贸n:**
1. Verificar que `.env` existe en la ra铆z del proyecto
2. Sin espacios alrededor del `=`: `VARIABLE=valor`
3. Sin comillas dobles innecesarias
4. Archivo con encoding UTF-8

### 馃捑 **Error: Permisos de archivos**
```
PermissionError: Cannot write to outputs/
```
**Soluci贸n:**
```bash
# Linux/macOS
chmod -R 755 outputs/

# Windows (como administrador)
icacls outputs /grant Everyone:F
```

## 馃敡 Instalaci贸n Avanzada

### 馃惓 **Con Docker (Pr贸ximamente)**
```bash
# Construir imagen
docker build -t dataconta .

# Ejecutar contenedor
docker run -it dataconta
```

### 馃彚 **Instalaci贸n Empresarial**

#### **Para M煤ltiples Usuarios**
```bash
# Instalaci贸n sistema
pip install -r requirements.txt --system

# Configuraci贸n compartida
sudo mkdir /etc/dataconta
sudo cp .env.template /etc/dataconta/
```

#### **Como Servicio (Linux)**
```bash
# Crear usuario servicio
sudo useradd -r -s /bin/false dataconta

# Configurar systemd
sudo cp dataconta.service /etc/systemd/system/
sudo systemctl enable dataconta
sudo systemctl start dataconta
```

## 馃搳 Verificaci贸n de Rendimiento

### 馃殌 **Benchmark Post-Instalaci贸n**
```bash
python -c "
import time
from src.infrastructure.adapters.siigo_api_adapter import SiigoAPIAdapter

# Test de rendimiento
start = time.time()
# Simular carga t铆pica
end = time.time()

print(f'鈿?Tiempo de carga: {end-start:.2f}s')
print('鉁?Instalaci贸n optimizada' if end-start < 5 else '鈿狅笍  Revisar rendimiento')
"
```

### 馃搱 **Monitoreo de Recursos**
```bash
# Durante ejecuci贸n
python -c "
import psutil
import os

process = psutil.Process(os.getpid())
print(f'馃捑 RAM: {process.memory_info().rss / 1024 / 1024:.1f} MB')
print(f'馃捇 CPU: {process.cpu_percent()}%')
"
```

---

隆Instalaci贸n completada! Contin煤a con la [馃帥锔?Gu铆a de Uso](Guia-de-Uso) para comenzar a usar DataConta.