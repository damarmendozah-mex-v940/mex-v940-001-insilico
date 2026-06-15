# \# MEX-V940-001 — Simulaciones In Silico

# 

# Simulaciones computacionales para el ensayo clínico \*\*MEX-V940-001\*\*: vacuna terapéutica personalizada de ARNm (V940 / mRNA-4157) más pembrolizumab en pacientes mexicanos con melanoma de alto riesgo resecado.

# 

# Proyecto desarrollado conforme al \*\*SPIRIT 2025 Statement\*\* (Chan et al., BMJ 2025) y al \*\*Elicit In Silico Clinical Trials Course – Free Software Inventory\*\*, usando exclusivamente software libre y de código abierto.

# 

# \## Contenido del repositorio## Notebooks

# 

# | Notebook | Descripción |

# |---|---|

# | `01\_parametros\_keynote942.ipynb` | Parámetros clínicos extraídos de KEYNOTE-942, población mexicana y modelo PBPK de V940 |

# | `02\_cohorte\_virtual\_mexicana.ipynb` | Generación de 1,000 pacientes virtuales mediante cópula gaussiana 7×7 |

# | `03\_validacion\_visualizacion.ipynb` | Recalibración de biomarcadores y panel de validación visual |

# 

# \## Cohorte virtual

# 

# `data/patients\_cohort.csv` contiene 1,000 pacientes sintéticos mexicanos con 14 variables clínicas: edad, sexo, peso, talla, IMC, estadio AJCC, TMB, expresión PD-L1 y score HLA.

# 

# \*\*Reproducibilidad:\*\* semilla fija `np.random.seed(940)`.

# 

# \## Fundamento clínico

# 

# Basado en los resultados de \*\*KEYNOTE-942\*\* (Weber et al., \*Lancet\* 2024;403:632-644):

# \- HR para SLR: 0.51 (IC95% 0.29–0.87, p=0.0095)

# \- Tasa de SLR a 2.5 años: 74.8% (V940+pembrolizumab) vs. 55.6% (pembrolizumab solo)

# 

# \## Licencia

# 

# MIT License — uso libre con atribución.

# 

# \## Estado del proyecto

# 

# 

