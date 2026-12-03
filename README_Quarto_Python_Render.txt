EJECUTAR PARA RENDERIZAR UN QUARTO DE PYTHON EN LA CONSOLA DE RSTUDIO:
Sys.setenv(
  QUARTO_PYTHON = "C:/Users/roberto.valiente/AppData/Local/anaconda3/python.exe"
)



CABECERA DE LOS APUNTES. YAML Y TABLA:

---
title: "Introducción a estructuras de datos"
author: "Roberto Valiente ([roberto.valiente@uah.es](mailto:roberto.valiente@uah.es))"
format:
  html:
    toc: true
    toc-location: right
    toc-depth: 3
    number-sections: true
    code-tools: false
    title-block-banner: true
    title-block-banner-color: "#ffffff"
editor: visual
jupyter: python3
---

<table style="width:100%; border:none; border-collapse:collapse;">
  <tr>
    <td style="width:70%; border:none; vertical-align:middle;">
      **Fundamentos de Programación TIG**<br>
      Máster en Tecnologías de la Información Geográfica (TIG)<br>
      Universidad de Alcalá
    </td>
    <td style="width:30%; border:none; text-align:right; vertical-align:middle;">
      <img src="../images/UAH-cabecera.png" width="180">
    </td>
  </tr>
</table>


U otra manera:
+-----------------------------------------------------------+-----------------------------:+
| \*\*Fundamentos de Programación TIG\*\*\                  | ![](images/UAH-cabecera.png) |
| Máster en Tecnologías de la Información Geográfica (TIG)\ |                              |
| Universidad de Alcalá                                     |                              |
+-----------------------------------------------------------+------------------------------+


A veces es necesario instalar pandas y seaborn en R reticulate:
reticulate::py_require(c("pandas", "seaborn"))
