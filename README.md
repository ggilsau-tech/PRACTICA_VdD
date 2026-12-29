# On han anat les botigues de barri? Turisme i comerç a Barcelona (2016–2024)

Projecte d'anàlisi i visualització de dades sobre la relació entre la pressió turística (pisos d'Airbnb), la transformació del comerç de proximitat (2016–2024) i l'exposició de la població de 65 anys o més amb perspectiva de gènere als 73 barris de Barcelona.

👉 **Visualització interactiva (Flourish Story):** (https://public.flourish.studio/story/3892934/).

---

## Preguntes clau

1. **On es concentra la pressió turística avui?** Càlcul d'un índex compost (0–100) a partir de la densitat d'Airbnb per cada 1.000 habitants i el pes de l'hostaleria (bars, restaurants i hotels).
2. **Més pisos d'Airbnb impliquen més pes de l'hostaleria?** Anàlisi de correlació (Spearman) sobre els 69 barris amb almenys 10 locals comercials analitzats.
3. **Com ha canviat el comerç entre el 2016 i el 2024?** Evolució per zones geogràfiques (*Nucli de Ciutat Vella*, *Entorn de Ciutat Vella* i *Resta de Barcelona*), barri a barri i per tipus concret d'activitat.
4. **Qui viu als barris més tensionats?** Distribució per sexe de la població de 65 anys o més segons el nivell de pressió turística.

---

## Estructura del repositori

```text
.
├── analisi_dades.ipynb      # Notebook de neteja, anàlisi i exportació en Python
├── output/                  # Dades processades utilitzades a Flourish
│   ├── barris_dades_finals.csv
│   ├── barris_dades_finals.geojson
│   ├── evolucio_comerc_2016_2024.csv
│   ├── evolucio_zones_2016_2024.csv
│   └── evolucio_activitats_2016_2024.csv
├── requirements.txt         # Dependències de Python
├── LICENSE                  # Llicència de codi obert
└── README.md
