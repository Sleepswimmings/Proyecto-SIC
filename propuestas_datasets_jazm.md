# Propuestas de bases de datos – Armando Zambrano

Proyecto Final – P1: propuestas de bases de datos para resolver regresión, clasificación y agrupamiento.

---

## Propuesta 1: Priorización de vulnerabilidades de ciberseguridad (NVD + KEV + EPSS)

### 1. Nombre y enlace
- **National Vulnerability Database (NVD, NIST):** https://nvd.nist.gov/developers/vulnerabilities
- **Catálogo KEV (Known Exploited Vulnerabilities) de CISA:** https://www.cisa.gov/known-exploited-vulnerabilities-catalog (espejo oficial: https://github.com/cisagov/kev-data)
- **EPSS (Exploit Prediction Scoring System) de FIRST:** https://www.first.org/epss/data

### 2. De qué trata y de dónde proviene
NVD es el catálogo público de vulnerabilidades de software (CVE) del NIST, de EE. UU. Cada registro trae una descripción en texto, el tipo de debilidad (CWE), los productos afectados y su puntaje de severidad CVSS (de 0 a 10). KEV es la lista de CISA con las vulnerabilidades que ya se usaron en ataques reales. EPSS es un modelo de FIRST que estima la probabilidad de que una vulnerabilidad se explote en los próximos 30 días; se usaría solo como punto de comparación.

El tema es muy actual: en abril de 2026, NIST dejó de analizar todas las vulnerabilidades y solo prioriza las de mayor riesgo, así que miles quedaron sin calificación.

### 3. Tamaño aproximado
- Cientos de miles de vulnerabilidades (solo en 2025 se publicaron más de 48,000).
- KEV tiene alrededor de 1,700 vulnerabilidades explotadas.
- Variables: el texto de la descripción más unos 10 a 15 campos estructurados (CWE, fabricante, producto, fechas, métricas CVSS y número de referencias).

### 4. Regresión
El puntaje CVSS base (de 0 a 10) a partir de la descripción y los metadatos, para estimar la severidad de las vulnerabilidades que nadie ha calificado.

### 5. Clasificación
Si una vulnerabilidad termina en el catálogo KEV, es decir, si se explota en la vida real o no. Como alternativa más balanceada, la severidad: baja, media, alta o crítica.

### 6. Agrupamiento
Agrupar las descripciones convertidas en vectores (embeddings de texto + K-Means o HDBSCAN) para descubrir familias de vulnerabilidades y ver cuáles concentran los ataques reales.

### 7. Interés e impacto social
Me interesa la ciberseguridad. Este semestre empecé una materia de seguridad en redes y comencé con los fundamentos de esta área.

---

## Propuesta 2: Predicción del uso de recursos de máquinas virtuales en la nube (Azure Public Dataset)

### 1. Nombre y enlace
- **Azure Public Dataset V2 (Microsoft):** https://github.com/Azure/AzurePublicDataset

### 2. De qué trata y de dónde proviene
Son trazas reales de máquinas virtuales (VMs) de Microsoft Azure, un subconjunto anonimizado de la carga de trabajo de una de sus regiones, publicado para investigación. Incluye las características de cada VM (núcleos, memoria, fechas de creación y borrado) y su uso de CPU cada 5 minutos.

### 3. Tamaño aproximado
- 2,695,548 VMs de 6,687 suscripciones durante 30 días.
- La tabla de VMs tiene unas 14 variables (núcleos, memoria, CPU máxima, CPU promedio, percentil 95 de CPU, categoría, fechas, etc.).
- Las lecturas completas suman alrededor de 1,900 millones de registros; para el proyecto se usaría la tabla de VMs y una muestra de lecturas.

### 4. Regresión
El uso de CPU en el percentil 95, o el tiempo de vida de la VM, a partir de lo que se sabe al momento de crearla.

### 5. Clasificación
La categoría de la VM: interactiva (por ejemplo, un servicio web) o tolerante a retrasos (procesamiento por lotes).

### 6. Agrupamiento
Perfiles de consumo: VMs casi ociosas, con ciclo diario, con picos o de procesamiento por lotes.

### 7. Interés e impacto social
Me interesa la arquitectura en la nube. Las VMs sobredimensionadas desperdician dinero y energía en los centros de datos; predecir su consumo permite ajustar tamaños, planear capacidad y reducir el impacto ambiental. Como extra, se podría estimar el ahorro con las listas de precios públicas de AWS, Azure, GCP y OCI.

---

## Propuesta 3: Brecha digital en México (Ookla + INEGI + CONEVAL)

### 1. Nombre y enlace
- **Ookla Open Data (velocidad de internet fijo y móvil):** https://github.com/teamookla/ookla-open-data
- **INEGI, Censo de Población y Vivienda 2020, resultados por AGEB y manzana urbana:** https://www.inegi.org.mx/contenidos/programas/ccpv/2020/doc/fd_agebmza_urbana_cpv2020.pdf
- **CONEVAL, Grado de Rezago Social por AGEB urbana 2020:** https://www.coneval.org.mx/Medicion/Documents/GRS_AGEB_2020/Nota_GRS_AGEB_urbana_2020.pdf

### 2. De qué trata y de dónde proviene
Ookla publica cada trimestre mediciones reales de velocidad de internet (bajada, subida, latencia y número de pruebas) en mosaicos de unos 610 × 610 metros, con datos hasta 2026. El INEGI aporta indicadores del Censo 2020 por AGEB, como viviendas con internet, con computadora o con celular, y escolaridad. CONEVAL clasifica cada AGEB urbana según su grado de rezago social. Se cruzan las tres fuentes por ubicación geográfica.

### 3. Tamaño aproximado
- Decenas de miles de AGEB urbanas en todo el país y varios trimestres de mediciones de Ookla.
- Después del cruce, cada fila es una AGEB con decenas de variables de conectividad y sociodemográficas.

### 4. Regresión
La velocidad promedio de descarga (Mbps) de una zona a partir de sus características sociodemográficas.

### 5. Clasificación
El grado de rezago social de la zona (muy bajo, bajo, medio, alto o muy alto) usando solo métricas de internet. La pregunta es si la calidad de la conexión refleja la situación social de una zona.

### 6. Agrupamiento
Perfiles de conectividad: zonas bien conectadas, zonas que dependen de datos móviles y zonas prácticamente desconectadas.

### 7. Interés e impacto social
El acceso a internet hoy define el acceso a educación, empleo y trámites. Identificar dónde es más grave la brecha digital en México ayuda a priorizar la inversión pública en conectividad.
