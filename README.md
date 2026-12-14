# Tiempos de enfriamiento en discos protoplanetarios con gap
### Condiciones para el dominio de la acomodación térmica colisional

Tesis de Licenciatura en Astronomía — Departamento de Astronomía, Universidad de Concepción (2026).
**Autor:** Sebastián Segura Alarcón · **Profesor guía:** Leonardo Krapp

📄 [Documento de tesis (PDF)](docs/tesis_segura_2026.pdf)

![Región donde t_coll domina el enfriamiento](figures/grilla_final_Mp_Sigmap.png)

## Pregunta

En un disco protoplanetario donde un planeta abre un gap, ¿bajo qué condiciones de densidad de gas Σ, opacidad κ y masa del planeta M_p el **tiempo de acomodación térmica colisional** gas–polvo (t_coll) domina el enfriamiento dentro del gap?

## Qué hace el código

- Construye un disco 2D (R, Z) tipo TW Hya (M⋆ = 0,88 M⊙): gas, polvo con distribución MRN y temperatura de disco pasivamente irradiado.
- Calcula las tres escalas de enfriamiento de Bae, Teague & Zhu (2021): radiativa t_rad, difusiva t_diff y colisional t_coll, más el tiempo de relajación t_relax = t_coll + max(t_rad, t_diff).
- Agrega el perfil analítico del gap de Duffell (2015) mediante un argumento opcional `planet`, sin alterar el modelo base.
- Barre la opacidad de Rosseland (κ_R = 4 y 10 cm²/g), la masa del planeta (1, 3, 5 y 10 M_J) y la densidad del disco.

## Resultados principales

- **Inversión de jerarquía en el gap:** con un Júpiter a 50 AU, Σ_g cae ~10 veces, t_diff ∝ ρ² baja ~100 veces y t_coll ∝ 1/ρ_d sube ~10 veces. Así, t_coll pasa a dominar en el midplane del gap.
- **La opacidad es secundaria:** dentro del rango DSHARP, t_coll domina en el 100 % del gap para ambos valores de κ_R.
- **Comportamiento en U con la densidad:** el enfriamiento es lento tanto a baja densidad (régimen colisional) como a alta densidad (régimen difusivo).
- **Respuesta:** el régimen colisional lento y ópticamente delgado aparece cuando la densidad en el fondo del gap es baja, Σ_p ≲ 0,1–0,3 g/cm². Ese umbral es similar para todas las masas: un planeta más masivo solo ayuda a vaciar el gap hasta llegar a él.

| Modelo base vs. Bae+2021 | Júpiter a 50 AU: mecanismo dominante |
|---|---|
| ![](figures/modelo_base_sin_planeta.png) | ![](figures/jupiter_50au_trelax_mecanismo.png) |

## Validación

17 tests automatizados, todos aprobados (detalle en el Apéndice A de la tesis):

| Grupo | Qué verifica |
|---|---|
| C-1 a C-3 | Estructura algebraica de t_coll (ρ_g se cancela, escala 1/ρ_d) |
| D-1 a D-5 | Escalamientos de t_diff (ρ², κ_R, T⁻³) y régimen óptico |
| V-1 a V-5 | Comparación cualitativa con la Fig. 2 de Bae+2021 |
| G-1 a G-4 | Modelo de gap: límites asintóticos y escalamiento con K en siete décadas |

Además, el código reproduce la Fig. 2 de Duffell (2015) ([figura](figures/duffell2015_fig2_reproduccion.png)).

## Estructura

```
notebooks/tesis_enfriamiento_gap.ipynb   modelo, tests, barridos y resultados
figures/                                 figuras generadas por el notebook
docs/tesis_segura_2026.pdf               documento de tesis
requirements.txt                         numpy, scipy, matplotlib, jupyter
```

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook notebooks/tesis_enfriamiento_gap.ipynb
```

## Referencias principales

- Bae, J., Teague, R. & Zhu, Z. (2021), ApJ 912, 56.
- Duffell, P. C. (2015), ApJL 807, L11.
- Chiang, E. I. & Goldreich, P. (1997), ApJ 490, 368.
- Birnstiel, T. et al. (2018), ApJL 869, L45.
- Malygin, M. G. et al. (2017), A&A 605, A30.
