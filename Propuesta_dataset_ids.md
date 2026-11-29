# Bases de datos relacionadas con redes y ciberseguridad

## 1. CICIDS2017 – Intrusion Detection Evaluation Dataset

**1. Nombre y enlace:** [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)

**2. Descripción:** Desarrollada por el Canadian Institute for Cybersecurity. Contiene registros de tráfico de red normal y malicioso, incluyendo ataques DDoS, DoS, Botnet y escaneo de puertos.

**3. Tamaño:** Aproximadamente 2.8 millones de registros y más de 80 características.

**4. Regresión:** Predecir la duración de una conexión mediante la variable `Flow Duration`.

**5. Clasificación:** Identificar si el tráfico es normal o malicioso mediante la variable `Label`.

**6. Agrupamiento:** Encontrar grupos de conexiones con comportamientos similares utilizando características del tráfico de red.

**7. Interés e impacto:** Me interesa porque está relacionada con las áreas de redes y ciberseguridad. Su análisis puede contribuir al desarrollo de sistemas de detección de intrusiones y prevención de ataques informáticos.

---

## 2. UNSW-NB15 Dataset

**1. Nombre y enlace:** [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

**2. Descripción:** Desarrollada por UNSW Canberra. Contiene tráfico de red normal y diferentes tipos de ataques informáticos, como DoS, exploits, fuzzers y reconocimiento.

**3. Tamaño:** Aproximadamente 2.54 millones de registros y 49 características.

**4. Regresión:** Predecir la duración de una conexión utilizando la variable `dur`.

**5. Clasificación:** Identificar el tipo de tráfico mediante la variable `attack_cat`.

**6. Agrupamiento:** Encontrar patrones de comportamiento entre conexiones normales y actividades maliciosas.

**7. Interés e impacto:** Me interesa porque permite analizar diferentes tipos de amenazas en redes y desarrollar modelos de aprendizaje automático que ayuden a identificar actividades sospechosas.

---

## 3. NSL-KDD Dataset

**1. Nombre y enlace:** [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html)

**2. Descripción:** Es una versión mejorada del conjunto de datos KDD Cup 99, utilizada para investigaciones sobre detección de intrusiones. Contiene conexiones de red normales y diferentes categorías de ataques.

**3. Tamaño:** Aproximadamente 148,517 registros entre entrenamiento y prueba, con 41 características por registro.

**4. Regresión:** Predecir la duración de una conexión mediante la variable `duration`.

**5. Clasificación:** Identificar si una conexión es normal o corresponde a un ataque utilizando la variable `label`.

**6. Agrupamiento:** Identificar grupos de conexiones con características similares para encontrar comportamientos anormales.

**7. Interés e impacto:** Me interesa porque permite estudiar la detección de anomalías en redes y experimentar con algoritmos de aprendizaje automático para mejorar la seguridad informática.
