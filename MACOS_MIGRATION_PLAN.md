# Plan de Migración a macOS - CAD2Data Pipeline

## Resumen Ejecutivo

**Autor**: Senior Staff Engineer
**Fecha**: 2026-01-04
**Proyecto**: cad2data-Revit-IFC-DWG-DGN-pipeline-with-conversion-validation-qto
**Objetivo**: Evaluar viabilidad y planificar migración a macOS

---

## 1. Análisis de Viabilidad

### 1.1 Evaluación General

| Aspecto | Viabilidad | Nivel de Esfuerzo |
|---------|------------|-------------------|
| **IFC Converter** | ✅ ALTA | Medio |
| **DWG Converter** | ✅ ALTA | Alto |
| **DGN Converter** | ✅ ALTA | Alto |
| **Revit Converter** | ⚠️ PARCIAL | Muy Alto |
| **Revit→IFC Converter** | ⚠️ PARCIAL | Muy Alto |
| **n8n Workflows** | ✅ ALTA | Bajo |
| **Python Pipelines** | ✅ ALTA | Bajo |
| **Revit Plugins (.msi)** | ❌ NO VIABLE | N/A |

### 1.2 Conclusión de Viabilidad

**SÍ ES VIABLE** migrar el pipeline a macOS con las siguientes consideraciones:
- **75% del pipeline** puede funcionar nativamente en macOS
- **25% restante** (conversión de archivos .rvt) requiere estrategia híbrida
- Los componentes de orquestación (n8n) y análisis (Python) son completamente portables

---

## 2. Arquitectura Actual vs Propuesta

### 2.1 Arquitectura Actual (Windows)

```
┌─────────────────────────────────────────────────────────────────────┐
│                         WINDOWS ONLY                                 │
├─────────────────────────────────────────────────────────────────────┤
│  INPUT FILES          CONVERTERS (.exe)           OUTPUT            │
│  ───────────          ─────────────────           ──────            │
│  .rvt ──────────────► RvtExporter.exe ──────────► .xlsx + .dae     │
│  .rvt ──────────────► RVT2IFCconverter.exe ─────► .ifc             │
│  .ifc ──────────────► IfcExporter.exe ──────────► .xlsx + .dae     │
│  .dwg ──────────────► DwgExporter.exe ──────────► .xlsx + .pdf     │
│  .dgn ──────────────► DgnExporter.exe ──────────► .xlsx            │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ DEPENDENCIES: Qt6 + ODA SDK + COLLADA + VC++ Runtime + libxl  │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 Arquitectura Propuesta (macOS Híbrida)

```
┌─────────────────────────────────────────────────────────────────────┐
│                         macOS NATIVE                                 │
├─────────────────────────────────────────────────────────────────────┤
│  .ifc ──────────────► IfcOpenShell (Python) ────► .xlsx + .dae     │
│  .dwg ──────────────► ODA SDK (macOS) ──────────► .xlsx + .pdf     │
│  .dgn ──────────────► ODA SDK (macOS) ──────────► .xlsx            │
│                                                                      │
│  n8n (Node.js) ─────► Cross-platform workflows                      │
│  Python ────────────► pandas, openpyxl, jupyter                     │
│  AI/LLM ────────────► OpenAI, Claude, Qdrant (cloud)               │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    HÍBRIDO (Para archivos .rvt)                     │
├─────────────────────────────────────────────────────────────────────┤
│  Opción A: Windows VM (Parallels/VMware)                            │
│  Opción B: Cloud Worker (Azure/AWS Windows VM)                      │
│  Opción C: Wine/CrossOver (experimental)                            │
│  Opción D: Microservicio Docker con Windows container               │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Análisis Detallado de Componentes

### 3.1 Dependencias Identificadas y Equivalentes macOS

| Dependencia Windows | Función | Equivalente macOS | Disponibilidad |
|---------------------|---------|-------------------|----------------|
| Qt6Core.dll, Qt6Gui.dll, Qt6Widgets.dll | Framework UI | Qt6 para macOS | ✅ Disponible |
| ODA SDK (TD_*.dll) | Lectura DWG/DGN | ODA SDK macOS | ✅ Licencia comercial |
| COLLADA (COLLADAFramework.dll) | Export 3D | OpenCOLLADA | ✅ Open Source |
| libxl.dll | Escritura Excel | xlsxwriter/openpyxl | ✅ Open Source |
| libssl.dll, libcrypto.dll | OpenSSL | OpenSSL/LibreSSL | ✅ Incluido en macOS |
| curl.dll | HTTP client | libcurl | ✅ Incluido en macOS |
| msvcp140.dll, concrt140.dll | VC++ Runtime | libc++ | ✅ Sistema nativo |

### 3.2 Ejecutables y Estrategia de Reemplazo

| Ejecutable | Tecnología Base | Estrategia macOS |
|------------|-----------------|------------------|
| **IfcExporter.exe** | ODA SDK + IFC parser | Reescribir con IfcOpenShell (Python) |
| **DwgExporter.exe** | ODA SDK | Compilar con ODA SDK macOS |
| **DgnExporter.exe** | ODA SDK | Compilar con ODA SDK macOS |
| **RvtExporter.exe** | API propietaria Revit | Híbrido (VM/Cloud/Wine) |
| **RVT2IFCconverter.exe** | API propietaria Revit | Híbrido (VM/Cloud/Wine) |

### 3.3 Análisis de Riesgo por Componente

```
RIESGO BAJO:      ████████████░░░░ IFC, Python, n8n, AI/LLM
RIESGO MEDIO:     ████████░░░░░░░░ DWG, DGN (requiere licencia ODA)
RIESGO ALTO:      ████░░░░░░░░░░░░ Revit (.rvt) conversión
```

---

## 4. Plan de Desarrollo por Fases

### FASE 1: Fundamentos (Semanas 1-4)

#### 1.1 Configuración del Entorno macOS

```bash
# Requisitos del sistema
- macOS 12 Monterey o superior
- Xcode Command Line Tools
- Homebrew
- Python 3.10+
- Node.js 18+
- Docker Desktop (opcional, para contenedores)
```

**Tareas:**
- [ ] Configurar ambiente de desarrollo macOS
- [ ] Instalar dependencias base (Homebrew, Python, Node.js)
- [ ] Configurar n8n en macOS (`npx n8n`)
- [ ] Verificar compatibilidad de workflows existentes

#### 1.2 Migración de Python Pipelines

**Cambios requeridos:**

```python
# ANTES (Windows)
path_conv = r"C:\DDC Converter Revit Community\datadrivenlibs"
file_path = r"D:\RVT_projects\2022 rstadvancedsampleproject.rvt"

# DESPUÉS (macOS)
import os
path_conv = os.path.expanduser("~/DDC_Converters/datadrivenlibs")
file_path = os.path.expanduser("~/Projects/2022_rstadvancedsampleproject.ifc")
```

**Archivos a modificar:**
- `DDC_in_additon/DDC_python_pipelines/1_DDC_Conversion of a single Revit project.ipynb`
- `DDC_in_additon/DDC_python_pipelines/2_DDC_BATCH_CONVERSION_of_project_Revit_IFC.ipynb`
- Todos los notebooks restantes (3-7)

**Entregables:**
- [ ] Fork de notebooks con paths multiplataforma
- [ ] Script de detección automática de OS
- [ ] Tests unitarios para cada notebook

---

### FASE 2: Conversor IFC Nativo (Semanas 5-8)

#### 2.1 Implementación con IfcOpenShell

**Nueva arquitectura:**

```python
# ifc_converter_macos.py
import ifcopenshell
import ifcopenshell.geom
import pandas as pd
from openpyxl import Workbook

class IFCConverter:
    def __init__(self, ifc_path: str):
        self.model = ifcopenshell.open(ifc_path)

    def extract_elements(self) -> pd.DataFrame:
        """Extrae todos los elementos IFC a DataFrame"""
        elements = []
        for element in self.model.by_type("IfcProduct"):
            props = self._get_properties(element)
            elements.append(props)
        return pd.DataFrame(elements)

    def export_to_xlsx(self, output_path: str):
        """Exporta a Excel compatible con formato DDC"""
        df = self.extract_elements()
        df.to_excel(output_path, index=False)

    def export_geometry_to_dae(self, output_path: str):
        """Exporta geometría a COLLADA/DAE"""
        settings = ifcopenshell.geom.settings()
        settings.set(settings.USE_WORLD_COORDS, True)
        # ... implementación de exportación DAE
```

**Dependencias Python:**
```bash
pip install ifcopenshell pandas openpyxl trimesh collada-export
```

**Tareas:**
- [ ] Desarrollar wrapper Python para IfcOpenShell
- [ ] Implementar extracción de propiedades IFC
- [ ] Implementar exportación a XLSX con formato DDC
- [ ] Implementar exportación de geometría a DAE
- [ ] Crear CLI compatible con parámetros del exe original
- [ ] Tests de integración con archivos IFC de muestra

---

### FASE 3: Conversores DWG/DGN (Semanas 9-14)

#### 3.1 Obtención de ODA SDK para macOS

**Prerequisitos:**
1. Registrarse en [Open Design Alliance](https://www.opendesign.com/)
2. Solicitar licencia de desarrollador
3. Descargar ODA SDK para macOS (ARM64 + x86_64)

**Estructura del proyecto:**

```
DDC_MACOS/
├── libs/
│   ├── ODA_SDK/           # SDK de Open Design Alliance
│   │   ├── lib/           # Bibliotecas dinámicas (.dylib)
│   │   └── include/       # Headers C++
│   └── Qt6/               # Framework Qt6
├── src/
│   ├── dwg_exporter/      # Código C++ conversor DWG
│   ├── dgn_exporter/      # Código C++ conversor DGN
│   └── common/            # Utilidades compartidas
├── python/
│   └── bindings/          # Python bindings (pybind11)
└── build/                 # CMake build output
```

#### 3.2 Desarrollo del Conversor DWG

```cpp
// dwg_exporter.cpp
#include <OdaCommon.h>
#include <DbDatabase.h>
#include <DbBlockTableRecord.h>

class DWGExporter {
public:
    void exportToXlsx(const OdString& dwgPath, const OdString& outputPath);
    void exportToPdf(const OdString& dwgPath, const OdString& outputPath);

private:
    void extractEntities(OdDbDatabasePtr pDb, ExcelWriter& writer);
};
```

**CMake Configuration:**
```cmake
cmake_minimum_required(VERSION 3.20)
project(DDC_Converters_macOS)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64")  # Universal binary

find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets)
find_package(ODA REQUIRED)

add_executable(DwgExporter
    src/dwg_exporter/main.cpp
    src/dwg_exporter/exporter.cpp
    src/common/xlsx_writer.cpp
)

target_link_libraries(DwgExporter
    Qt6::Core
    ODA::DWG
    ODA::Kernel
)
```

**Tareas:**
- [ ] Configurar ODA SDK en macOS
- [ ] Adaptar código C++ para compilar con Clang
- [ ] Crear binarios universales (ARM64 + Intel)
- [ ] Implementar firma de código (codesign) para Gatekeeper
- [ ] Crear DMG instalador para distribución
- [ ] Python bindings opcionales

---

### FASE 4: Estrategia Híbrida para Revit (Semanas 15-18)

#### 4.1 Opción A: Microservicio Windows en Cloud

**Arquitectura:**

```
┌──────────────────┐     HTTPS/API      ┌──────────────────────┐
│   macOS Client   │ ─────────────────► │  Azure/AWS Windows   │
│   (n8n/Python)   │                    │  VM + RvtExporter    │
└──────────────────┘                    └──────────────────────┘
        │                                         │
        │  1. Upload .rvt                        │
        │  2. Request conversion                 │
        │  3. Receive .xlsx + .dae               │
        └─────────────────────────────────────────┘
```

**API Design:**
```python
# revit_cloud_service.py
from fastapi import FastAPI, UploadFile
from azure.storage.blob import BlobServiceClient

app = FastAPI()

@app.post("/convert/rvt-to-xlsx")
async def convert_revit(file: UploadFile):
    """
    1. Upload to Azure Blob
    2. Trigger Windows VM conversion
    3. Return download URL
    """
    pass
```

#### 4.2 Opción B: Parallels/VMware Automation

```python
# revit_vm_bridge.py
import subprocess
import paramiko

class RevitVMBridge:
    def __init__(self, vm_ip: str, credentials: dict):
        self.ssh = paramiko.SSHClient()
        self.ssh.connect(vm_ip, **credentials)

    def convert_rvt(self, local_rvt_path: str) -> str:
        """
        1. Copiar .rvt a VM compartida
        2. Ejecutar RvtExporter.exe via SSH
        3. Recuperar .xlsx resultante
        """
        # Copiar archivo
        sftp = self.ssh.open_sftp()
        remote_path = f"/shared/{os.path.basename(local_rvt_path)}"
        sftp.put(local_rvt_path, remote_path)

        # Ejecutar conversión
        cmd = f'RvtExporter.exe "{remote_path}"'
        stdin, stdout, stderr = self.ssh.exec_command(cmd)

        # Recuperar resultado
        output_path = remote_path.replace('.rvt', '_rvt.xlsx')
        local_output = local_rvt_path.replace('.rvt', '_rvt.xlsx')
        sftp.get(output_path, local_output)

        return local_output
```

#### 4.3 Opción C: Wine/CrossOver (Experimental)

```bash
# Instalación de CrossOver
brew install --cask crossover

# Crear bottle para DDC
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle DDC_Converters \
    RvtExporter.exe "input.rvt"
```

**Nota:** Esta opción tiene compatibilidad limitada debido a las dependencias de Windows API en los exportadores.

**Tareas Fase 4:**
- [ ] Evaluar y seleccionar solución híbrida óptima
- [ ] Implementar servicio cloud (si se elige Opción A)
- [ ] Desarrollar bridge para VM (si se elige Opción B)
- [ ] Documentar limitaciones y fallbacks
- [ ] Tests de integración end-to-end

---

### FASE 5: Migración de n8n Workflows (Semanas 19-20)

#### 5.1 Adaptación de Paths

**Cambios en JSON workflows:**

```json
// ANTES (Windows)
{
  "name": "path_to_converter",
  "value": "C:\\Converters\\datadrivenlibs\\RvtExporter.exe",
  "type": "string"
}

// DESPUÉS (macOS)
{
  "name": "path_to_converter",
  "value": "/usr/local/bin/ddc-converters/IfcExporter",
  "type": "string"
}
```

#### 5.2 Script de Migración Automática

```python
# migrate_n8n_workflows.py
import json
import os
import re

def migrate_workflow(input_path: str, output_path: str):
    with open(input_path, 'r') as f:
        workflow = json.load(f)

    # Reemplazar paths Windows por macOS
    path_mappings = {
        r'C:\\[^"]*\\RvtExporter\.exe': '/usr/local/bin/ddc/RvtExporter',
        r'C:\\[^"]*\\IfcExporter\.exe': '/usr/local/bin/ddc/IfcExporter',
        r'C:\\[^"]*\\DwgExporter\.exe': '/usr/local/bin/ddc/DwgExporter',
        r'C:\\[^"]*\\DgnExporter\.exe': '/usr/local/bin/ddc/DgnExporter',
        r'C:\\': '/Users/Shared/DDC/',
        r'\\\\': '/',
    }

    workflow_str = json.dumps(workflow)
    for pattern, replacement in path_mappings.items():
        workflow_str = re.sub(pattern, replacement, workflow_str)

    with open(output_path, 'w') as f:
        f.write(workflow_str)

# Migrar todos los workflows
for i in range(1, 10):
    migrate_workflow(
        f'n8n_{i}_*.json',
        f'n8n_macos_{i}_*.json'
    )
```

**Workflows a migrar:**
- [ ] `n8n_1_Revit_IFC_DWG_Conversation_simple.json`
- [ ] `n8n_2_All_Settings_Revit_IFC_DWG_Conversation_simple.json`
- [ ] `n8n_3_CAD-BIM-Batch-Converter-Pipeline.json`
- [ ] `n8n_4_Validation_CAD_BIM_Revit_IFC_DWG.json`
- [ ] `n8n_5_CAD_BIM_Automatic_Classification_with_LLM_and_RAG.json`
- [ ] `n8n_6_Construction_Price_Estimation_with_LLM_for_Revt_and_IFC.json`
- [ ] `n8n_7_Carbon_Footprint_CO2_Estimator_for_Revit_and_IFC.json`
- [ ] `n8n_8_Revit_IFC_DWG_Conversation_EXTRACT_Phase_with_Parse_XLSX.json`
- [ ] `n8n_9_CAD_BIM_Quantity_TakeOff_HTML_Report_Generator.json`

---

### FASE 6: Testing y QA (Semanas 21-23)

#### 6.1 Matriz de Pruebas

| Test Case | Input | Expected Output | Priority |
|-----------|-------|-----------------|----------|
| IFC 2x3 → XLSX | sample.ifc | _ifc.xlsx con elementos | Alta |
| IFC 4.0 → XLSX | sample_ifc4.ifc | _ifc.xlsx con elementos | Alta |
| IFC → DAE | sample.ifc | Geometría 3D exportada | Media |
| DWG 2018 → XLSX | plan.dwg | _dwg.xlsx con entidades | Alta |
| DWG → PDF | plan.dwg | Dibujo PDF | Media |
| DGN v8 → XLSX | model.dgn | _dgn.xlsx con elementos | Alta |
| Batch IFC | folder/*.ifc | Múltiples XLSX | Alta |
| n8n workflow | Manual trigger | Pipeline completo | Alta |
| AI Classification | XLSX data | Clasificación Omniclass | Media |

#### 6.2 Entorno de Testing

```bash
# Estructura de tests
tests/
├── fixtures/
│   ├── sample_ifc2x3.ifc
│   ├── sample_ifc4.ifc
│   ├── sample_dwg2018.dwg
│   └── sample_dgn_v8.dgn
├── test_ifc_converter.py
├── test_dwg_converter.py
├── test_dgn_converter.py
├── test_n8n_workflows.py
└── conftest.py
```

```python
# test_ifc_converter.py
import pytest
from ddc_macos import IFCConverter

class TestIFCConverter:
    @pytest.fixture
    def sample_ifc(self):
        return "tests/fixtures/sample_ifc2x3.ifc"

    def test_extract_elements(self, sample_ifc):
        converter = IFCConverter(sample_ifc)
        df = converter.extract_elements()
        assert len(df) > 0
        assert 'ID' in df.columns
        assert 'Category' in df.columns

    def test_export_xlsx_format(self, sample_ifc, tmp_path):
        converter = IFCConverter(sample_ifc)
        output = tmp_path / "output.xlsx"
        converter.export_to_xlsx(str(output))

        # Verificar formato DDC
        import pandas as pd
        df = pd.read_excel(output)
        assert df.columns[0] == 'ID'
```

---

### FASE 7: Documentación y Release (Semanas 24-26)

#### 7.1 Documentación Técnica

- [ ] README_MACOS.md con instrucciones de instalación
- [ ] Guía de migración desde Windows
- [ ] API Reference para nuevos convertidores
- [ ] Troubleshooting guide

#### 7.2 Empaquetado y Distribución

```bash
# Estructura de distribución
DDC_Converters_macOS/
├── bin/
│   ├── IfcExporter          # Binario universal
│   ├── DwgExporter          # Binario universal
│   └── DgnExporter          # Binario universal
├── lib/
│   ├── libODA.dylib
│   └── libQt6Core.dylib
├── python/
│   ├── ddc_converters/      # Paquete Python
│   └── requirements.txt
├── workflows/
│   └── n8n_macos_*.json     # Workflows adaptados
├── install.sh               # Script de instalación
└── README_MACOS.md
```

**Script de instalación:**
```bash
#!/bin/bash
# install.sh

# Verificar macOS
if [[ "$(uname)" != "Darwin" ]]; then
    echo "Este instalador es solo para macOS"
    exit 1
fi

# Instalar dependencias
brew install python@3.11 node qt@6

# Instalar binarios
sudo cp -r bin/* /usr/local/bin/ddc/
sudo cp -r lib/* /usr/local/lib/ddc/

# Instalar paquete Python
pip install ./python/

# Configurar PATH
echo 'export PATH="/usr/local/bin/ddc:$PATH"' >> ~/.zshrc

echo "✅ DDC Converters instalado correctamente"
```

---

## 5. Estimación de Recursos

### 5.1 Equipo Recomendado

| Rol | Cantidad | Dedicación |
|-----|----------|------------|
| Senior C++ Developer | 1 | 100% |
| Python Developer | 1 | 75% |
| DevOps Engineer | 1 | 50% |
| QA Engineer | 1 | 50% |

### 5.2 Infraestructura

| Recurso | Propósito | Costo Estimado |
|---------|-----------|----------------|
| Mac Mini M2 (desarrollo) | Build & testing | $1,299 |
| ODA SDK License | DWG/DGN support | ~$2,000/año |
| Azure Windows VM | Revit hybrid | ~$150/mes |
| Apple Developer Account | Code signing | $99/año |

### 5.3 Dependencias Externas

- **Open Design Alliance Membership**: Requerido para DWG/DGN
- **Qt Commercial License** (opcional): Para distribución comercial
- **IfcOpenShell**: Open source (LGPL)

---

## 6. Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| ODA SDK incompatibilidad ARM64 | Media | Alto | Usar Rosetta 2 / builds Intel |
| Performance degradación Wine | Alta | Medio | Priorizar solución cloud |
| Cambios en IFC schema | Baja | Medio | Actualizar IfcOpenShell |
| Apple Silicon compatibility | Baja | Alto | Universal binaries |
| Licenciamiento Qt6 | Baja | Medio | Evaluar LGPL vs comercial |

---

## 7. Métricas de Éxito

| Métrica | Target | Medición |
|---------|--------|----------|
| Conversión IFC exitosa | 99% | Tests automatizados |
| Conversión DWG exitosa | 95% | Tests automatizados |
| Paridad de funcionalidad | 90% | Feature comparison matrix |
| Performance (IFC) | ≤ 2x Windows | Benchmark suite |
| Adopción usuarios macOS | 30% de usuarios nuevos | Analytics |

---

## 8. Cronograma Visual

```
Semana:  1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21  22  23  24  25  26
         ├───────────────┼───────────────┼───────────────────────┼───────────────┼───────┼───────────┼───────┤
FASE 1:  ████████████████
         Fundamentos

FASE 2:                  ████████████████
                         IFC Converter

FASE 3:                                  ████████████████████████
                                         DWG/DGN Converters

FASE 4:                                                          ████████████████
                                                                 Revit Híbrido

FASE 5:                                                                          ████████
                                                                                 n8n Workflows

FASE 6:                                                                                  ████████████
                                                                                         Testing & QA

FASE 7:                                                                                              ████████
                                                                                                     Release
```

---

## 9. Conclusión

La migración del pipeline CAD2Data a macOS **ES VIABLE** con un enfoque híbrido:

1. **Nativos en macOS**: IFC, DWG, DGN, n8n, Python, AI/LLM
2. **Híbridos**: Conversión de archivos Revit (.rvt)
3. **No migrable**: Plugins de Revit (Revit no existe en macOS)

El proyecto puede completarse en **aproximadamente 6 meses** con un equipo dedicado, resultando en un pipeline que cubre el **~75% de funcionalidad nativa** y el **100% mediante solución híbrida**.

---

## Apéndice A: Comandos de Referencia

```bash
# Verificar arquitectura del sistema
uname -m  # arm64 para Apple Silicon, x86_64 para Intel

# Instalar dependencias base
brew install python@3.11 node cmake qt@6

# Instalar IfcOpenShell
pip install ifcopenshell

# Ejecutar n8n
npx n8n

# Firmar binarios para Gatekeeper
codesign --sign "Developer ID Application: ..." --timestamp --options runtime DwgExporter
```

## Apéndice B: Referencias

- [Open Design Alliance](https://www.opendesign.com/)
- [IfcOpenShell Documentation](https://ifcopenshell.org/)
- [Qt for macOS](https://doc.qt.io/qt-6/macos.html)
- [n8n Documentation](https://docs.n8n.io/)
- [Apple Developer - Code Signing](https://developer.apple.com/documentation/security/code_signing_services)
