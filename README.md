# OpenmcPebble

Analisis model desain bahan bakar pebble menggunakan [OpenMC](https://docs.openmc.org/).

Repository ini berisi model simulasi Monte Carlo untuk bahan bakar pebble-bed yang
menggunakan partikel TRISO, meliputi:

- `KP_TRISO.ipynb` - notebook untuk membangun geometri, material, dan pengaturan simulasi TRISO/pebble
- `hasil.ipynb` - notebook untuk memproses statepoint dan memvisualisasikan hasil simulasi
- `geometry.xml`, `materials.xml`, `settings.xml`, `tallies.xml` - input deck OpenMC
- `statepoint.250.h5`, `summary.h5` - hasil simulasi
- `hasil/` - gambar hasil simulasi

## Hasil Simulasi

### Plot partikel TRISO

Distribusi partikel TRISO di dalam matriks grafit pebble.

![Plot partikel TRISO](hasil/plot_triso.png)

### Plot partikel bahan bakar pebble

Geometri pebble bed dengan cangkang dan distribusi partikel TRISO yang acak.

![Plot partikel bahan bakar pebble](hasil/plot_pebble.png)

### Distribusi fluks neutron

Distribusi fluks neutron pada potongan bidang tengah reaktor (tally mesh 50x50x50).

![Distribusi fluks neutron](hasil/flux_neutron.png)

### Laju reaksi

Laju reaksi pada bahan bakar pebble.

![Laju reaksi](hasil/laju_reaksi.png)

### Nilai k-eff terhadap batches simulasi

Evolusi nilai k-eff selama simulasi; nilai konvergen menunjukkan sistem tercapai kritikalitas.

![Plot nilai k-eff terhadap batches simulasi](hasil/keff_batches.png)