# Semana 14: Metagenómica shotgun con datos de secuenciación Nanopore

## Logro de la sesión:

Al finalizar la sesión, el estudiante procesa lecturas shotgun Nanopore de suelo y rizosfera, infiere el perfil taxonómico de la comunidad a partir de las lecturas, ensambla y agrupa contigs en MAGs, evalúa su calidad, y anota en el metagenoma funciones metabólicas, rasgos de promoción del crecimiento vegetal, genes de resistencia y virulencia, plásmidos y clústeres de metabolitos secundarios. Además, contrasta el perfil shotgun con el perfil 16S que obtuvo para las mismas muestras en la Semana 13.

## Estructura de la práctica:

1. Acceso al servidor de cómputo
2. Muestras y preparación de la carpeta de trabajo
3. Control de calidad de las lecturas crudas
4. Filtrado por calidad y longitud con chopper
5. Eliminación de lecturas humanas
6. Perfil taxonómico a partir de las lecturas (Kraken2) y comparación con el 16S de la Semana 13
7. Ensamblaje del metagenoma con Flye
7b. Ensamblaje con metaMDBG y comparación con referencias (QUAST y metaQUAST)
8. Binning y evaluación de MAGs (MetaBAT2 y CheckM2)
9. Anotación de los contigs con Bakta
10. Envío de los análisis en línea (eggNOG-mapper y antiSMASH)
11. Anotación funcional: categorías COG y rutas metabólicas de KEGG
12. Rasgos de promoción del crecimiento vegetal (búsqueda dirigida y PGPg_finder)
13. Genes de resistencia y de virulencia (RGI y ABRicate)
14. Plásmidos (MOB-suite)
15. Clústeres de metabolitos secundarios (antiSMASH)

> **De las semanas anteriores a la Semana 14:**
> - **Semana 04:** control de calidad, limpieza de lecturas y Kraken2 sobre un aislamiento.
> - **Semana 05:** ensamblaje con Flye, métricas con QUAST y validación con CheckM, siempre sobre **un solo genoma**.
> - **Semana 06:** anotación con Bakta, KEGG, búsqueda de genes PGP, PGPg_finder, resistencia, virulencia, plásmidos y antiSMASH, también sobre **un solo genoma**.
> - **Semana 13:** perfil 16S completo con EMU de los suelos de lomas y de la rizosfera de arándano.
>
> Esta práctica junta todo eso, pero el punto de partida cambia: el FASTQ ya no proviene de una bacteria aislada, sino de **todo el ADN extraído del suelo**. Cada lectura puede venir de una especie distinta, y de la mayoría de esas especies hay muy pocas lecturas. Por eso el ensamblaje queda fragmentado, la mayor parte de los contigs no se agrupa en ningún MAG y la anotación describe el **potencial de la comunidad**, no el de un organismo.

## Flujo de trabajo:

### Lecturas, taxonomía y ensamblaje (secciones 3 a 8):

```mermaid
flowchart LR
    subgraph LEC["Lecturas"]
        direction LR
        A["FASTQ shotgun (2 muestras por grupo)"] --> B["NanoPlot + MultiQC"]
        A --> C["chopper (Q ≥ 10; ≥ 1 000 pb)"]
        C --> D["minimap2 vs. humano (descontaminación)"]
        D --> E["seqkit replace (nombres únicos)"]
        E --> F["Kraken2 PlusPF + Krona/Pavian"]
        F --> G["Comparación con EMU 16S (Semana 13)"]
    end
    subgraph ENS["Ensamblaje y MAGs"]
        direction LR
        E --> H["Flye --meta / metaMDBG"]
        H --> I["QUAST + contigs circulares"]
        H --> J["minimap2 + samtools (cobertura)"]
        J --> K["MetaBAT2 (bins)"]
        K --> L["CheckM2 (completitud y contaminación)"]
    end
```

### Anotación del metagenoma (secciones 9 a 15):

```mermaid
flowchart LR
    subgraph ANN["Anotación"]
        direction LR
        A["Contigs de Flye"] --> B["Bakta --meta"]
        B --> C["COG (Bakta) + KO (Bakta / eggNOG-mapper)"]
        C --> D["KEGG Mapper Reconstruct"]
        B --> E["Genes PGP (búsqueda dirigida)"]
        A --> F["PGPg_finder (las dos muestras)"]
        A --> G["RGI (CARD) + ABRicate (VFDB)"]
        A --> H["MOB-suite (plásmidos)"]
        A --> I["antiSMASH (contigs ≥ 5 kb)"]
    end
```

## Programas requeridos:

### Programas de acceso al servidor:

PuTTY v0.79 https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
   - **Descripción:** cliente SSH para establecer conexiones de línea de comandos con el servidor.

WinSCP v6.1 https://winscp.net/eng/download.php
   - **Descripción:** cliente SFTP con interfaz gráfica para transferir archivos entre su computadora y el servidor. En esta práctica se usa para descargar los reportes HTML, las tablas y los archivos que se cargan en las herramientas en línea.

### Programas bioinformáticos:

NanoPlot y MultiQC (ya usados en la Semana 13)
   - **Descripción:** NanoPlot resume la longitud y la calidad de las lecturas de cada muestra; MultiQC junta los reportes en uno solo para compararlas.

chopper v0.15 https://github.com/wdecoster/chopper
   - **Descripción:** filtra lecturas Nanopore por calidad media y longitud. Reemplaza a NanoFilt, del mismo autor, y es bastante más rápido.

Minimap2 v2.29 https://github.com/lh3/minimap2
   - **Descripción:** alineador de lecturas largas. Aquí se usa dos veces: para retirar las lecturas humanas y para alinear las lecturas contra los contigs y calcular su cobertura.

SAMtools https://www.htslib.org/
   - **Descripción:** manipula alineamientos en formato SAM/BAM: los ordena, los indexa, extrae lecturas no alineadas y calcula estadísticas de alineamiento.

SeqKit v2 https://bioinf.shenwei.me/seqkit/
   - **Descripción:** estadísticas y manipulación de archivos FASTA/FASTQ.

Kraken2 v2.1.3 https://github.com/DerrickWood/kraken2
   - **Descripción:** asigna cada lectura a un taxón comparando sus k-meros con una base de datos. Se usa la base **PlusPF** (bacterias, arqueas, virus, humano, protozoos y hongos). Ya lo usó en la Semana 04 para evaluar la contaminación de un aislamiento; aquí describe una comunidad completa.

KrakenTools y Krona https://github.com/jenniferlu717/KrakenTools · https://github.com/marbl/Krona
   - **Descripción:** `kreport2krona.py` convierte el reporte de Kraken2 al formato de Krona, y `ktImportText` genera un gráfico HTML interactivo de anillos concéntricos, de dominio a especie.

Flye v2.9 https://github.com/fenderglass/Flye/
   - **Descripción:** ensamblador de lecturas largas usado en la Semana 05. Con la opción `--meta` ajusta sus parámetros para comunidades con coberturas muy desiguales entre especies.

metaMDBG v1.4 https://github.com/GaetanBenoitDev/metaMDBG
   - **Descripción:** ensamblador de metagenomas basado en un grafo de De Bruijn sobre *minimizers*. Su modo nanoMDBG (`--in-ont`) corrige errores de lecturas Nanopore R10 antes de ensamblar. Es más rápido que Flye y, en comunidades complejas, recupera más MAGs de alta calidad.

QUAST v5.2.0 http://quast.sourceforge.net/
   - **Descripción:** calcula métricas de contigüidad de los ensamblajes (número de contigs, N50, longitud total). metaQUAST, incluido en QUAST, compara además los contigs con genomas de referencia.

MetaBAT2 https://bitbucket.org/berkeleylab/metabat
   - **Descripción:** agrupa contigs en *bins* (borradores de genomas) usando la composición de tetranucleótidos de cada contig y su cobertura. `jgi_summarize_bam_contig_depths`, incluido en MetaBAT2, calcula la cobertura de cada contig a partir del BAM.

CheckM2 v1.0.2 https://github.com/chklovski/CheckM2
   - **Descripción:** estima la completitud y la contaminación de cada bin con modelos de aprendizaje automático, a partir de las funciones de sus proteínas (DIAMOND contra UniRef100/KEGG). A diferencia de CheckM v1, usado en la Semana 05, no depende de genes marcadores de un linaje, por lo que evalúa mejor los bins de linajes poco representados, como la mayoría de los del suelo.

Bakta v1.12.1 https://github.com/oschwengers/bakta
   - **Descripción:** anotador usado en la Semana 06. Con la opción `--meta` predice los genes en modo metagenoma, sin entrenar el predictor con un genoma único.

RGI v6 (CARD) https://card.mcmaster.ca
   - **Descripción:** *Resistance Gene Identifier*. Predice genes de resistencia a antimicrobianos comparando las proteínas predichas con los modelos curados de la base CARD, y clasifica cada hallazgo como *Perfect*, *Strict* o *Loose*.

ABRicate v1.0.1 https://github.com/tseemann/abricate
   - **Descripción:** búsqueda por BLAST de genes de virulencia (VFDB) en contigs; ya usado en la Semana 06.

MOB-suite v3.1.9 https://github.com/phac-nml/mob-suite
   - **Descripción:** clasifica los contigs como cromosómicos o plasmídicos y tipifica los plásmidos por su replicón y su relaxasa; ya usado en la Semana 06.

PGPg_finder v1.1.0 https://github.com/tpellegrinetti/PGPg_finder
   - **Descripción:** identifica genes asociados a rasgos de promoción del crecimiento vegetal con la ontología de PLaBAse; ya usado en la Semana 06.

### Herramientas bioinformáticas en línea:

Pavian https://fbreitwieser.shinyapps.io/pavian/
   - **Descripción:** visualiza y compara reportes de Kraken2 de varias muestras (diagramas de Sankey y tablas comparativas).

eggNOG-mapper https://eggnog-mapper.cgmlab.org/
   - **Descripción:** asigna función por ortología (COG, KEGG, GO, EC); ya usado en la Semana 06.

KEGG Mapper Reconstruct https://www.genome.jp/kegg/mapper/reconstruct.html
   - **Descripción:** reconstruye rutas y módulos metabólicos a partir de una lista de KO. Reemplaza al servidor KAAS de años anteriores: los KO se obtienen ahora de Bakta o de eggNOG-mapper.

antiSMASH (versión bacteriana) https://antismash.secondarymetabolites.org/
   - **Descripción:** identifica clústeres de genes biosintéticos de metabolitos secundarios; ya usado en la Semana 06.

GTDB skani https://gtdb.ecogenomic.org/tools/skani
   - **Descripción:** clasifica un genoma por ANI frente a los genomas de GTDB; ya usado en la Semana 05. Aquí es opcional, para el mejor MAG.

## Metodología:

## 1. Acceso al servidor de cómputo

### Abrir el programa PuTTY, colocar el hostname ( 10.142.250.66 ) y port ( 22 ), y dar clic en Open:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/92f89dbb-1a21-411d-adb5-38fe486a5567" />

**Figura 1.** Ventana de configuración de PuTTY. En *Host Name* se coloca la dirección IP del servidor y en *Port* el puerto 22 (SSH).

> **Comentario (figura 1):** antes de abrir la sesión, vaya a **Connection** y en *Seconds between keepalives* escriba **30**. Varios pasos de esta práctica (Flye, Kraken2, Bakta) tardan decenas de minutos; si la conexión se corta, el comando en curso se interrumpe y hay que repetirlo.

### En la terminal abierta, escribir su usuario y contraseña correspondiente para tener acceso al servidor de cómputo Tensor:

<img width="700" alt="image" src="https://github.com/user-attachments/assets/4d246e93-c59c-4749-a2dd-03db25c53654" />

**Figura 2.** Terminal de PuTTY al iniciar la sesión. Al escribir la contraseña no se muestran caracteres en pantalla.

### Abrir el programa WinSCP, colocar el hostname ( 10.142.250.66 ) y port ( 22 ), escribir su usuario y contraseña, y hacer clic en Login:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ef4dc253-ce4a-417d-b761-39692d2a011a" />

**Figura 3.** Ventana de inicio de sesión de WinSCP.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/577debca-6085-47c5-9bbd-73688bfa8bb0" />

**Figura 4.** Sesión de WinSCP abierta: a la izquierda su computadora y a la derecha el servidor.

### Uso compartido del servidor

El servidor tiene 64 hilos y 180 GB de RAM, y lo usan **6 grupos a la vez**. Cada grupo usa como máximo **10 hilos**, y los pasos que más memoria consumen llevan opciones para no saturarla:

| Paso | Riesgo | Cómo se controla en esta guía |
|---|---|---|
| Kraken2 (base PlusPF) | La base ocupa 87 GB: un solo proceso usa casi la mitad de la RAM. Con `--memory-mapping` el servidor la lee del disco a ~8 MB/s y Kraken2 tarda más de una hora | **Un grupo a la vez**, por turnos; los reportes se comparten en `/data/2026_2/metagenomics/shotgun/kraken2/` (sección 6) |
| Flye `--meta` y metaMDBG | Poca memoria (~1 GB), pero varios minutos por muestra | 10 hilos; ensamble **una muestra a la vez** |
| Bakta | ~8 GB y hasta 20 min por muestra en un metagenoma | 10 hilos; una muestra a la vez |

> **Comentario:** no aumente el número de hilos ni quite estas opciones. Si el servidor se queda sin memoria, el sistema detiene el proceso que más usa (aparece `Killed`), que puede ser el suyo o el de otro grupo.

## 2. Muestras y preparación de la carpeta de trabajo

### Las muestras

Este semestre se secuenciaron por shotgun ocho de las muestras de suelo que analizó por 16S en la Semana 13 (cuatro suelos de lomas bajo *Gorgonidium* y cuatro rizosferas de arándano) y dos muestras de masato, una bebida fermentada amazónica: `MC3` (comercial) y `MT4` (tradicional). Los archivos ya están submuestreados (~340 MB cada uno) para que el análisis quepa en la sesión.

> **Muestra demostrativa:** las salidas que se muestran en esta guía corresponden a **MC3**, el masato comercial. Es una comunidad simple, con pocas especies dominantes, y sirve de contraste con los suelos: con la misma cantidad de lecturas, el masato produce genomas casi completos y los suelos, no. Los comandos están escritos para las muestras del grupo 1; cada grupo los ejecuta con las suyas.

```bash
ls -lh /data/2026_2/metagenomics/shotgun/fastq/

total 3,3G
-rw-r--r-- 1 fguzman fguzman 342M nov 27 20:01 1R4.fastq.gz
-rw-r--r-- 1 fguzman fguzman 341M nov 27 20:01 2R2.fastq.gz
-rw-r--r-- 1 fguzman fguzman 341M nov 27 20:00 3R3.fastq.gz
-rw-r--r-- 1 fguzman fguzman 338M nov 27 20:00 4R4.fastq.gz
-rw-r--r-- 1 fguzman fguzman 331M nov 27 20:00 M3_P1.fastq.gz
-rw-r--r-- 1 fguzman fguzman 331M nov 27 19:59 M3_P2.fastq.gz
-rw-r--r-- 1 fguzman fguzman 337M nov 27 19:59 M5_P2.fastq.gz
-rw-r--r-- 1 fguzman fguzman 336M nov 27 19:59 M6_P1.fastq.gz
-rw-r--r-- 1 fguzman fguzman 320M nov 28 08:53 MC3.fastq.gz
-rw-r--r-- 1 fguzman fguzman 363M nov 28 08:52 MT4.fastq.gz
```

> **Comentario:**
> - Los archivos que empiezan con `M` son suelos de lomas bajo *Gorgonidium*: el número es la réplica (M3, M5, M6) y `P1` o `P2`, el punto de muestreo, igual que en la Semana 13.
> - Los archivos `1R4`, `2R2`, `3R3` y `4R4` son rizosferas de arándano.
> - `MC3` y `MT4` son masatos comercial y tradicional.
> - Cada archivo tiene ~340 MB: unas cien veces más datos que un barcode de 16S de la Semana 13 (5 MB).

Cada grupo trabaja con **dos muestras**: una propia, que extrajo y secuenció, y una de su grupo par de la Semana 13. Los dos grupos de un par analizan muestras comparables (dos puntos de lomas o dos cordilleras):

| Par | Grupo | Muestra propia | Muestra del grupo par | Comparación |
|---|---|---|---|---|
| G1 + G4 | 1 | M3_P1 | M3_P2 (G4) | Punto P1 frente a P2 |
| | 4 | M3_P2 | M3_P1 (G1) | Punto P2 frente a P1 |
| G3 + G5 | 3 | M6_P1 | M5_P2 (G5) | Punto P1 frente a P2 |
| | 5 | M5_P2 | M6_P1 (G3) | Punto P2 frente a P1 |
| G2 + G6 | 2 | 1R4 (Cordillera Negra) | 2R2 (G6, Cordillera Blanca) | Negra frente a Blanca |
| | 6 | 2R2 (Cordillera Blanca) | 1R4 (G2, Cordillera Negra) | Blanca frente a Negra |

> **Comentario:**
> - **Kraken2:** cada grupo clasifica **solo su muestra propia** y sube el reporte a la carpeta común (sección 6); el reporte de la segunda muestra lo copia de ahí, porque lo generó su grupo par.
> - Los dos grupos de cada par analizan las mismas dos muestras: sus resultados deben coincidir. Si no coinciden, alguno cambió un parámetro.
> - `MC3` es la muestra demostrativa de la guía. `3R3`, `4R4` y `MT4` quedan como muestras opcionales.
> - En toda la guía, los comandos están escritos con `M3_P1` y `1R4` como ejemplo. Cambie los nombres de las muestras por los suyos.

### Crear la estructura de carpetas

```bash
mkdir -p ~/metagenomics/shotgun/{01_qc/nanoplot_crudo,02_lecturas,03_kraken2,04_ensamblaje,05_binning/M3_P1_bins,05_binning/1R4_bins,06_bakta,07_kegg,08_pgp/genomas,09_resistencia,10_plasmidos,11_antismash}

cd ~/metagenomics/shotgun
```

> **Comentario:**
> - Las llaves `{...}` crean varias carpetas en un solo comando; `-p` crea las intermedias y no da error si alguna ya existe.
> - Las carpetas están numeradas en el orden del análisis, como en la Semana 13. **Todos los comandos de esta guía se ejecutan desde `~/metagenomics/shotgun`**, con rutas relativas a esta carpeta. Si cierra la terminal, vuelva a entrar con `cd ~/metagenomics/shotgun`.
> - Cambie `M3_P1` y `1R4` en `05_binning/` por sus muestras.

```bash
tree -L 1 ~/metagenomics/shotgun
```

> **Comentario:** debe ver las 11 carpetas numeradas, todavía vacías.

## 3. Control de calidad de las lecturas crudas

```bash
conda activate quality
```

> **Comentario:** activa el entorno de NanoPlot, MultiQC, chopper y seqkit (el mismo de la Semana 13).

### Reporte de NanoPlot de la muestra M3_P1

```bash
NanoPlot -t 10 --fastq /data/2026_2/metagenomics/shotgun/fastq/M3_P1.fastq.gz --only-report -p M3_P1_ -o 01_qc/nanoplot_crudo
```

> **Comentario:**
> - Mismos parámetros que en la Semana 13. El prefijo `-p M3_P1_` evita que la segunda muestra sobrescriba los archivos de la primera.
> - Tarda más que con el 16S: el archivo tiene decenas de miles de lecturas de varios kb.

### Reporte de NanoPlot de la muestra 1R4

```bash
NanoPlot -t 10 --fastq /data/2026_2/metagenomics/shotgun/fastq/1R4.fastq.gz --only-report -p 1R4_ -o 01_qc/nanoplot_crudo
```

### Revisar las estadísticas de cada muestra

```bash
cat 01_qc/nanoplot_crudo/M3_P1_NanoStats.txt
```

```bash
cat 01_qc/nanoplot_crudo/1R4_NanoStats.txt
```

> **Comentario:**
> - La estructura del reporte es la misma que en la Semana 13: resumen general, lecturas sobre cada umbral de calidad y las cinco lecturas de mayor calidad y longitud.
> - La diferencia está en la **longitud**. En el 16S todas las lecturas medían ~1 500 pb, el tamaño del amplicón. En shotgun el ADN se fragmenta al azar durante la extracción, así que la longitud refleja lo íntegro que salió el ADN del suelo: la mediana puede estar entre 1 y 8 kb, y el N50 es mayor que la mediana.
> - Anote, para cada muestra, el número de lecturas, el total de bases, la mediana y el N50 de longitud, la calidad media y el porcentaje >Q10. Son los datos crudos de la tabla de lecturas de la bitácora.
> - **Total bases** es el dato que más pesa en un metagenoma: con ~1 Gb repartida entre miles de especies del suelo, solo las más abundantes tendrán cobertura suficiente para ensamblarse.


**Ejemplo con MC3 — estadísticas de NanoPlot:**

```bash
cat 01_qc/nanoplot_crudo/MC3_NanoStats.txt

General summary:         
Mean read length:                4,361.8
Mean read quality:                  17.3
Median read length:              3,154.0
Median read quality:                22.7
Number of reads:                91,706.0
Read length N50:                 7,873.0
STDEV read length:               4,145.1
Total bases:               400,005,434.0
Number, percentage and megabases of reads above quality cutoffs
>Q10:   86498 (94.3%) 377.8Mb
>Q15:   80258 (87.5%) 353.0Mb
>Q20:   63926 (69.7%) 286.6Mb
>Q25:   27760 (30.3%) 106.3Mb
>Q30:   6274 (6.8%) 8.2Mb
Top 5 highest mean basecall quality scores and their read lengths
1:      50.0 (14)
2:      49.9 (27)
3:      49.6 (8)
4:      48.9 (78)
5:      48.6 (45)
Top 5 longest reads and their mean basecall quality score
1:      182356 (3.0)
2:      141900 (4.3)
3:      123672 (3.0)
4:      86069 (4.1)
5:      33195 (13.6)
```

> **Comentario (MC3):**
> - 91 706 lecturas y 400 Mb en total. La mediana de longitud es 3 154 pb y el N50, 7 873 pb: a diferencia del 16S (~1 500 pb), en shotgun la longitud depende de lo íntegro que salió el ADN.
> - El 94,3 % de las lecturas supera Q10, así que chopper conservará la mayoría por calidad. Las que descarte serán sobre todo las menores de 1 000 pb.
> - Las cinco lecturas más largas (de 33 a 182 kb) tienen calidad de 3 a 14: son lecturas muy largas pero llenas de errores, y chopper las eliminará.

### Reporte conjunto con MultiQC

```bash
multiqc 01_qc/nanoplot_crudo -o 01_qc/multiqc_crudo -n shotgun_multiqc_crudo
```

> **Comentario:** junta los dos reportes de NanoPlot en `shotgun_multiqc_crudo.html`. Descárguelo con WinSCP junto con los HTML de NanoPlot.

> **Punto de control:** Compare los histogramas de longitud de sus dos muestras. ¿Cuál tiene lecturas más largas? Una extracción de suelo con fragmentos cortos dará contigs más cortos en la sección 7.

## 4. Filtrado por calidad y longitud con chopper

### Filtrar la muestra M3_P1

```bash
chopper -i /data/2026_2/metagenomics/shotgun/fastq/M3_P1.fastq.gz -q 10 -l 1000 --threads 10 | gzip > 02_lecturas/M3_P1_chopper.fastq.gz
```

> **Comentario:**
> - `-q 10`: conserva las lecturas con calidad media ≥ Q10, igual que en la Semana 13.
> - `-l 1000`: longitud mínima de 1 000 pb. A diferencia del 16S, **no hay longitud máxima**: en shotgun una lectura larga no es un concatémero, sino un fragmento largo de ADN, justo lo que más ayuda al ensamblaje.
> - `| gzip >`: chopper escribe las lecturas sin comprimir por la salida estándar; `gzip` las comprime.
> - Al terminar, chopper informa cuántas lecturas conservó (`Kept ... reads out of ...`). Anótelo.
> - No se usa Porechop: las lecturas ya salieron del *basecalling* con Dorado sin adaptadores ni barcodes.

### Filtrar la muestra 1R4

```bash
chopper -i /data/2026_2/metagenomics/shotgun/fastq/1R4.fastq.gz -q 10 -l 1000 --threads 10 | gzip > 02_lecturas/1R4_chopper.fastq.gz
```


**Ejemplo con MC3 — chopper:**

```bash
chopper -i /data/2026_2/metagenomics/shotgun/fastq/MC3.fastq.gz -q 10 -l 1000 --threads 10 | gzip > 02_lecturas/MC3_chopper.fastq.gz

Kept 62287 reads out of 91706 reads
```

> **Comentario (MC3):**
> - Se conservó el 67,9 % de las lecturas. Como el 94 % superaba Q10, la mayor parte de la pérdida se debe a las lecturas menores de 1 000 pb, no a la calidad.

## 5. Eliminación de lecturas humanas

Durante la toma de muestras, la extracción y la preparación de la librería, las muestras reciben ADN de quien las manipula. Esas lecturas no forman parte de la comunidad del suelo y, si se ensamblan, aparecen como contigs eucariotas. Se retiran alineando todas las lecturas contra el genoma humano y conservando solo las que **no** se alinean.

```bash
conda activate shotgun

which minimap2 samtools
```

> **Comentario:** activa el entorno `shotgun`, que reúne minimap2, samtools, Kraken2, KrakenTools, Krona, Flye, QUAST y MetaBAT2: se usa hasta la sección 8. `which` muestra la ruta de cada programa y confirma que el entorno se activó bien.

### Retirar las lecturas humanas de M3_P1

```bash
minimap2 -ax map-ont -t 10 /data/BL16/nanopore/shotgun_24_1/homo/homo_index.mmi 02_lecturas/M3_P1_chopper.fastq.gz | samtools fastq -n -f 4 - | gzip > 02_lecturas/M3_P1_sin_humano.fastq.gz
```

> **Comentario:**
> - `minimap2 -ax map-ont`: alinea lecturas Nanopore y escribe el resultado en formato SAM. El índice `.mmi` es el genoma humano ya indexado, para no rehacerlo cada vez.
> - `samtools fastq -f 4`: convierte de SAM a FASTQ solo las lecturas con la bandera 4 (`unmapped`), es decir, las que **no** se alinearon al genoma humano. `-n` conserva el nombre original de la lectura y `-` indica que la entrada viene de la tubería.
> - En la guía del semestre anterior también se retiraba el genoma bovino; aquí no hace falta, porque las muestras son de suelo.
> - El ADN de la planta (arándano o *Gorgonidium*) **no** se retira: no hay un genoma de referencia de esas especies en el servidor. Esas lecturas quedarán, sobre todo, como no clasificadas en Kraken2.

### Retirar las lecturas humanas de 1R4

```bash
minimap2 -ax map-ont -t 10 /data/BL16/nanopore/shotgun_24_1/homo/homo_index.mmi 02_lecturas/1R4_chopper.fastq.gz | samtools fastq -n -f 4 - | gzip > 02_lecturas/1R4_sin_humano.fastq.gz
```


**Ejemplo con MC3 — lecturas humanas (últimas líneas de la salida):**

```bash
minimap2 -ax map-ont -t 10 /data/BL16/nanopore/shotgun_24_1/homo/homo_index.mmi 02_lecturas/MC3_chopper.fastq.gz | samtools fastq -n -f 4 - | gzip > 02_lecturas/MC3_sin_humano.fastq.gz

samtools: /opt/anaconda3/envs/shotgun/bin/../lib/libtinfow.so.6: no version information available (required by samtools)
[M::main::10.194*0.92] loaded/built the index for 706 target sequence(s)
[M::mm_idx_stat] kmer size: 15; skip: 10; is_hpc: 0; #seq: 706
[M::worker_pipeline::128.427*0.74] mapped 62287 sequences
[M::main] Real time: 128.847 sec; CPU: 95.518 sec; Peak RSS: 8.485 GB
[M::bam2fq_mainloop] discarded 0 singletons
[M::bam2fq_mainloop] processed 62239 reads
```

> **Comentario (MC3):**
> - Los avisos `no version information available` de samtools son advertencias de bibliotecas del entorno; no afectan el resultado.
> - `loaded/built the index for 706 target sequence(s)`: el índice humano tiene 706 secuencias (cromosomas y fragmentos), 3,3 Gb en total.
> - `mapped 62287 sequences`: minimap2 procesó todas las lecturas filtradas. `processed 62239 reads`: samtools escribió 62 239 lecturas **no** humanas. Se retiraron 48 lecturas humanas (0,08 %).
> - `Peak RSS: 8.485 GB`: el índice humano ocupa ~8,5 GB de RAM.

### Dar nombres únicos a las lecturas

```bash
seqkit replace -p '.+' -r 'M3_P1_{nr}' 02_lecturas/M3_P1_sin_humano.fastq.gz -o 02_lecturas/M3_P1_final.fastq.gz

seqkit replace -p '.+' -r '1R4_{nr}' 02_lecturas/1R4_sin_humano.fastq.gz -o 02_lecturas/1R4_final.fastq.gz
```

> **Comentario:**
> - Igual que en la Semana 05: `-p '.+'` toma el nombre completo de cada lectura y `-r 'M3_P1_{nr}'` lo reemplaza por el nombre de la muestra y un número correlativo (`M3_P1_1`, `M3_P1_2`...).
> - Dorado puede dividir una lectura en dos y dejar dos lecturas con el mismo identificador; Flye y otros programas fallan o descartan lecturas cuando hay nombres repetidos. Además, con el prefijo de la muestra se sabe de dónde viene cada lectura.
> - **`M3_P1_final.fastq.gz` y `1R4_final.fastq.gz` son las lecturas que se usan en el resto de la práctica.**

### Estadísticas de las lecturas en cada etapa

```bash
seqkit stats -a -T -j 10 02_lecturas/*.fastq.gz > 01_qc/seqkit_lecturas.tsv

LC_ALL=C awk -F'\t' -v OFS='\t' 'NR==1{for(i=1;i<=NF;i++) c[$i]=i} {sub(/.*\//,"",$1); print $1, $c["num_seqs"], $c["sum_len"], $c["avg_len"], $c["N50"], $c["AvgQual"]}' 01_qc/seqkit_lecturas.tsv | column -t
```

> **Comentario:**
> - **Comando:** `seqkit stats` calcula las estadísticas de los seis FASTQ de la carpeta (tres etapas por muestra) y `awk` muestra solo las columnas útiles, buscándolas por su nombre, como en la Semana 13.
> - **Qué revisar en la salida:** para cada muestra hay tres filas: `_chopper` (después del filtrado), `_sin_humano` (después de retirar las lecturas humanas) y `_final` (renombradas). La fila `_final` debe tener exactamente el mismo número de lecturas que `_sin_humano`: el renombrado no quita ni agrega lecturas.
> - Con el `Number of reads` de NanoPlot (crudas) y el `num_seqs` de estas filas, calcule qué porcentaje de lecturas se perdió en el filtrado y cuántas lecturas humanas se retiraron. En suelo, la fracción humana suele ser menor al 1 %; un valor mucho mayor indica contaminación durante la manipulación.


**Ejemplo con MC3 — lecturas en cada etapa:**

```bash
LC_ALL=C awk -F'\t' -v OFS='\t' 'NR==1{for(i=1;i<=NF;i++) c[$i]=i} {sub(/.*\//,"",$1); print $1, $c["num_seqs"], $c["sum_len"], $c["avg_len"], $c["N50"], $c["AvgQual"]}' 01_qc/seqkit_lecturas.tsv | column -t

file                     num_seqs  sum_len    avg_len  N50   AvgQual
MC3_chopper.fastq.gz     62287     365645616  5870.3   8046  19.95
MC3_final.fastq.gz       62239     365329238  5869.8   8045  19.96
MC3_sin_humano.fastq.gz  62239     365329238  5869.8   8045  19.96
```

> **Comentario (MC3):**
> - Después de chopper quedan 365,6 Mb (91 % de las bases crudas): se perdió el 32 % de las lecturas, pero solo el 9 % de las bases, porque las descartadas eran cortas.
> - La calidad media subió de 17,3 (NanoPlot, crudas) a 19,95, y la longitud media, de 4 362 a 5 870 pb.
> - `_final` y `_sin_humano` son idénticos en número de lecturas y bases: el renombrado no cambia el contenido.

## 6. Perfil taxonómico a partir de las lecturas y comparación con el 16S

### Clasificación de las lecturas con Kraken2

**Ejemplo con MC3:**

```bash
conda activate shotgun

kraken2 --db /data/db/kraken2/k2_pluspf --threads 10 --use-names --output 03_kraken2/MC3.kraken --report 03_kraken2/MC3.report 02_lecturas/MC3_final.fastq.gz

Loading database information... done.
62239 sequences (365.33 Mbp) processed in 7.991s (467.3 Kseq/m, 2743.06 Mbp/m).
  61967 sequences classified (99.56%)
  272 sequences unclassified (0.44%)
```

> **Comentario:**
> - `--db`: base PlusPF. Además de bacterias, arqueas y virus, incluye humano, hongos y protozoos: a diferencia del 16S, el shotgun ve también a los eucariotas.
> - `--use-names`: escribe el nombre del taxón junto a su identificador en `--output`.
> - `--output`: una línea por lectura, con su clasificación. `--report`: el resumen por taxón, el archivo que se usa en adelante.
> - **Resultado:** `Loading database information` tardó ~6 min, el tiempo de leer los 87 GB de la base a la RAM. La clasificación de las 62 239 lecturas tomó **8 segundos**. Kraken2 clasificó el 99,56 % de las lecturas: casi todas las bacterias del masato tienen genomas de referencia. En un suelo, este porcentaje será mucho menor.
> - No se usa `--memory-mapping` (leer la base desde el disco sin cargarla): en este servidor esa opción hizo que Kraken2 leyera a ~8 MB/s y tardara más de una hora.

### Clasificar sus muestras por turnos y compartir los reportes

Kraken2 carga la base completa en la RAM: **87 GB por proceso**, casi la mitad de la memoria del servidor. Por eso solo puede correr **un grupo a la vez**. El docente indica el turno de cada grupo; espere el suyo.

```bash
kraken2 --db /data/db/kraken2/k2_pluspf --threads 10 --use-names --output 03_kraken2/M3_P1.kraken --report 03_kraken2/M3_P1.report 02_lecturas/M3_P1_final.fastq.gz
```

> **Comentario:** clasifique **solo su muestra propia** (cambie `M3_P1` por ella). Tarda ~7 minutos. Al terminar, avise al docente para que pase el turno al grupo siguiente. Son 6 turnos, ~45 minutos en total.

Suba su reporte a la carpeta común, para que los demás grupos lo usen:

```bash
cp 03_kraken2/M3_P1.report /data/2026_2/metagenomics/shotgun/kraken2/

ls -lh /data/2026_2/metagenomics/shotgun/kraken2/
```

Cuando su grupo par haya subido su reporte, cópielo desde la carpeta común:

```bash
cp /data/2026_2/metagenomics/shotgun/kraken2/1R4.report 03_kraken2/
```

> **Comentario:** solo se comparten los `.report` (unos KB), no los `.kraken` (una línea por lectura, cientos de MB). No sobrescriba el reporte de otro grupo: si su muestra ya está en la carpeta común, cópiela en vez de volver a clasificarla.

### Lecturas por dominio

```bash
awk -F'\t' '$4=="U" || $4=="D" {n=$6; gsub(/^ +/,"",n); print $1"\t"$2"\t"n}' 03_kraken2/M3_P1.report

awk -F'\t' '$4=="U" || $4=="D" {n=$6; gsub(/^ +/,"",n); print $1"\t"$2"\t"n}' 03_kraken2/1R4.report
```

> **Comentario:**
> - **Comando:** el reporte de Kraken2 tiene 6 columnas: (1) porcentaje de lecturas del clado, (2) lecturas del clado, (3) lecturas asignadas directamente a ese taxón, (4) código del rango (`U` sin clasificar, `D` dominio, `P` filo, `C` clase, `O` orden, `F` familia, `G` género, `S` especie), (5) identificador del NCBI y (6) nombre, sangrado con espacios según su nivel. `awk` conserva las filas de rango `U` y `D`, y `gsub` quita los espacios del nombre.
> - **Qué revisar en la salida:** el porcentaje sin clasificar y el reparto entre *Bacteria*, *Archaea*, *Eukaryota* y *Viruses*.
>   - En suelo, **es normal que una gran parte de las lecturas quede sin clasificar** (con frecuencia más del 40 %): la mayoría de los microorganismos del suelo no tiene un genoma en las bases de datos, y el ADN de la planta no está en PlusPF.
>   - Compare las dos muestras. ¿Cuál tiene más lecturas eucariotas? En la rizosfera se espera más ADN de hongos y de la planta.


**Ejemplo con MC3 — lecturas por dominio:**

```bash
awk -F'\t' '$4=="U" || $4=="D" {n=$6; gsub(/^ +/,"",n); print $1"\t"$2"\t"n}' 03_kraken2/MC3.report

  0.44  272     unclassified
 99.48  61917   Bacteria
  0.06  36      Eukaryota
```

> **Comentario (MC3):**
> - El 99,48 % de las lecturas es bacteriano y solo el 0,44 % quedó sin clasificar. En el masato casi no hay ADN eucariota (0,06 %): la yuca y las levaduras aportan poco ADN frente a las bacterias.

### Gráfico de Krona con las dos muestras

```bash
kreport2krona.py -r 03_kraken2/M3_P1.report -o 03_kraken2/M3_P1.krona

kreport2krona.py -r 03_kraken2/1R4.report -o 03_kraken2/1R4.krona

ktImportText 03_kraken2/M3_P1.krona,M3_P1 03_kraken2/1R4.krona,1R4 -o 03_kraken2/krona_grupo1.html
```

> **Comentario:**
> - `kreport2krona.py`: convierte cada reporte de Kraken2 en una tabla de linajes que Krona puede leer.
> - `ktImportText archivo,nombre`: la coma permite dar un nombre a cada muestra. Con dos archivos en el mismo comando, el HTML tiene un selector para pasar de una muestra a la otra.
> - Descargue `krona_grupo1.html` con WinSCP y ábralo en el navegador. Con un clic en un anillo, el gráfico se centra en ese taxón.

<!-- FIGURA: captura de Krona de una muestra, con el anillo de Bacteria desplegado -->

**Figura 5.** Gráfico de Krona del perfil de Kraken2. Los anillos van del dominio (centro) a la especie (exterior); el ancho de cada sector es proporcional al número de lecturas.

### Comparar las muestras en Pavian

Descargue los dos archivos `.report`, entre a https://fbreitwieser.shinyapps.io/pavian/, cárguelos juntos en *Upload samples* y revise las pestañas *Sample* (diagrama de Sankey de cada muestra) y *Comparison* (tabla de taxones de las dos muestras, lado a lado).

<!-- FIGURA: Sankey de Pavian de una muestra -->

**Figura 6.** Diagrama de Sankey de Pavian. Cada columna es un rango taxonómico y el grosor de cada banda, el número de lecturas que fluye de un taxón a sus descendientes.

<!-- FIGURA: pestaña Comparison de Pavian a nivel de género -->

**Figura 7.** Pestaña *Comparison* de Pavian a nivel de género, con las dos muestras del grupo.

### Comparar el perfil shotgun con el perfil 16S de la Semana 13

La misma muestra de suelo se analizó con dos métodos. El 16S amplifica un solo gen de bacterias y arqueas; el shotgun secuencia todo el ADN sin amplificar. Compare los géneros dominantes de cada método.

**Géneros bacterianos según Kraken2 (shotgun):**

```bash
LC_ALL=C awk -F'\t' '{n=$6; gsub(/^ +/,"",n)} $4=="D"{dom=n; if(n=="Bacteria") b=$2} $4=="G" && dom=="Bacteria"{r[n]=$2} END{for(g in r) printf "%s\t%.2f\n", g, r[g]/b*100}' 03_kraken2/M3_P1.report | LC_ALL=C sort -t$'\t' -k2,2gr | head -n 15
```

> **Comentario:**
> - **Comando:** el reporte recorre el árbol de arriba abajo. Cada vez que encuentra un dominio (`$4=="D"`), `awk` guarda su nombre en `dom`, y si es *Bacteria*, guarda sus lecturas en `b`. Luego, para cada género que cuelga de *Bacteria*, guarda sus lecturas. Al final divide las lecturas de cada género entre las de *Bacteria* y multiplica por 100.
> - Así el porcentaje es **sobre las lecturas bacterianas**, no sobre todas las lecturas: es la escala comparable con EMU, que solo ve bacterias y arqueas. `sort -k2,2gr` ordena de mayor a menor y `head -n 15` deja los 15 primeros géneros.
> - `LC_ALL=C`: igual que en la Semana 13, evita que la configuración en español del servidor lea mal los decimales.


**Ejemplo con MC3 — géneros bacterianos según Kraken2:**

```bash
LC_ALL=C awk -F'\t' '{n=$6; gsub(/^ +/,"",n)} $4=="D"{dom=n; if(n=="Bacteria") b=$2} $4=="G" && dom=="Bacteria"{r[n]=$2} END{for(g in r) printf "%s\t%.2f\n", g, r[g]/b*100}' 03_kraken2/MC3.report | LC_ALL=C sort -t$'\t' -k2,2gr | head -n 15

Carnobacterium  41.87
Pseudomonas     29.08
Leuconostoc     24.07
Brochothrix     3.87
Enterococcus    0.24
Variovorax      0.16
Exiguobacterium 0.07
Rhodococcus     0.07
Phyllobacterium 0.05
Vagococcus      0.05
Arthrobacter    0.04
Lacticaseibacillus      0.03
Psychrobacter   0.03
Paenarthrobacter        0.02
Streptococcus   0.02
```

> **Comentario (MC3):**
> - Tres géneros suman el 95 % de las lecturas bacterianas: *Carnobacterium* (41,9 %), *Pseudomonas* (29,1 %) y *Leuconostoc* (24,1 %).
> - **Contraste con el 16S de la misma muestra:** el perfil EMU de MC3 era ~50 % *Exiguobacterium* y ~33 % *Leuconostoc*, con *Carnobacterium* y *Pseudomonas* como minoritarios. En el shotgun, *Exiguobacterium* cae a 0,07 %. *Leuconostoc* coincide entre métodos; *Exiguobacterium* no. Es un caso extremo de lo que se discute abajo: el resultado depende del método, y conviene confirmarlo con una tercera evidencia (los MAGs y metaQUAST de las secciones 7 y 8 apuntan en la misma dirección que Kraken2).

**Géneros según EMU (16S, Semana 13), para la misma muestra:**

```bash
LC_ALL=C awk -F'\t' 'NR==1{for(i=1;i<=NF;i++) c[$i]=i; next} $c["tax_id"] ~ /^[0-9]+$/ {g=($c["genus"]=="") ? "Sin_genero" : $c["genus"]; a[g]+=$c["abundance"]*100} END{for(g in a) printf "%s\t%.2f\n", g, a[g]}' /data/2026_2/metagenomics/metataxonomic/taxonomy/grupo1/barcode94_rel-abundance.tsv | LC_ALL=C sort -t$'\t' -k2,2gr | head -n 15
```

> **Comentario:**
> - **Comando:** lee la tabla de EMU de la Semana 13 (`barcode94` = M3_P1), ubica las columnas por su nombre, omite las filas que no son taxones (`unmapped`, `mapped_unclassified`...) y suma la abundancia de todas las especies de cada género.
> - Cambie la carpeta (`grupo1`) y el barcode por los de su muestra (tabla de la sección 2). La segunda muestra del grupo 1 (`1R4`) está en la carpeta del grupo 2 o del grupo 6; búsquela con `ls /data/2026_2/metagenomics/metataxonomic/taxonomy/grupo*/`.
> - **Qué comparar:** ¿coinciden los géneros más abundantes? Las diferencias son esperables y tienen causas conocidas:
>   - **Número de copias del operón ribosomal:** el 16S cuenta copias del gen; un género con 10 copias por genoma aparece sobrerrepresentado frente a uno con 1 o 2. El shotgun cuenta ADN, proporcional al tamaño del genoma.
>   - **Sesgo de los primers:** los primers 27F/1492R no amplifican igual a todos los grupos; el shotgun no amplifica.
>   - **Base de datos:** EMU compara contra 16S de RefSeq y rrnDB; Kraken2, contra genomas completos de RefSeq. Un género con muchos 16S descritos pero pocos genomas secuenciados aparece en EMU y falta en Kraken2.
>   - **Resolución:** Kraken2 asigna las lecturas ambiguas a un rango superior (familia u orden), así que sus porcentajes por género suman bastante menos de 100 %.

> **Punto de control:** Elabore una tabla con los 10 géneros más abundantes de cada método para cada muestra. ¿Qué filos dominan según cada método? ¿Qué grupos detecta el shotgun que el 16S no puede detectar (hongos, virus)?

## 7. Ensamblaje del metagenoma con Flye y metaMDBG

```bash
flye --nano-hq 02_lecturas/M3_P1_final.fastq.gz --meta --threads 10 --out-dir 04_ensamblaje/M3_P1_flye
```

> **Comentario:**
> - `--nano-hq`: lecturas de alta precisión (modelo `sup` de Dorado), como en la Semana 05.
> - `--meta`: modo metagenoma. Flye deja de suponer que todo el ADN tiene la misma cobertura (un genoma) y acepta contigs con coberturas muy distintas, desde especies dominantes hasta especies con 3x o 5x.
> - No se usa `--genome-size`: en un metagenoma no hay un tamaño de genoma que estimar.
> - Con MC3 tardó 5,5 min y usó 1,2 GB de RAM; con un suelo, ~2 min. **Ensamble una muestra a la vez.**

```bash
flye --nano-hq 02_lecturas/1R4_final.fastq.gz --meta --threads 10 --out-dir 04_ensamblaje/1R4_flye
```

### Copiar los ensamblajes con nombres cortos

```bash
cp 04_ensamblaje/M3_P1_flye/assembly.fasta 04_ensamblaje/M3_P1_assembly.fasta

cp 04_ensamblaje/1R4_flye/assembly.fasta 04_ensamblaje/1R4_assembly.fasta
```

> **Comentario:** a diferencia de la Semana 05, se copia (`cp`) en lugar de mover (`mv`), para que la carpeta de Flye quede completa. **Los archivos `_assembly.fasta` son la entrada de las secciones 8 a 15.**

### Estadísticas del ensamblaje según Flye

```bash
tail -n 12 04_ensamblaje/M3_P1_flye/flye.log
```

> **Comentario:**
> - **Qué revisar en la salida:** el bloque `Assembly statistics` del final del registro, el mismo de la Semana 05: `Total length`, `Fragments`, `Fragments N50`, `Largest frg` y `Mean coverage`.
> - Compare con el ensamblaje del aislamiento de la Semana 05 (3 contigs, N50 de ~4,9 Mb). En un suelo se esperan **cientos o miles de contigs** con un N50 de decenas de kb. No es un mal ensamblaje: la mayoría de las especies tiene muy pocas lecturas para formar contigs largos.
> - `Total length` no es el tamaño de un genoma, sino la suma de los fragmentos de todos los genomas que se pudieron ensamblar.


**Ejemplo con MC3 — estadísticas de Flye:**

```bash
tail -n 12 04_ensamblaje/MC3_flye/flye.log

[2026-11-28 10:25:45] root: INFO: Assembly statistics:

        Total length:   20625210
        Fragments:      132
        Fragments N50:  653184
        Largest frg:    3408529
        Scaffolds:      0
        Mean coverage:  17
```

> **Comentario (MC3):**
> - 132 contigs que suman 20,6 Mb, con N50 de 653 kb y un contig de 3,4 Mb. Para comparar: el genoma de un aislamiento (Semana 05) mide ~5 Mb. Aquí se ensamblaron varios genomas a la vez.
> - Cobertura media de 17x: baja para un aislamiento, pero suficiente porque la comunidad tiene pocas especies.

### Contigs más largos y contigs circulares

```bash
grep -v "^#" 04_ensamblaje/M3_P1_flye/assembly_info.txt | sort -t$'\t' -k2,2nr | head -n 10 | cut -f 1-4
```

> **Comentario:**
> - **Comando:** `grep -v "^#"` quita el encabezado de `assembly_info.txt` (visto en la Semana 05), `sort -k2,2nr` ordena por la columna 2 (longitud) de mayor a menor y `cut -f 1-4` deja el nombre, la longitud, la cobertura y la circularidad.
> - **Qué revisar en la salida:** los contigs más largos suelen tener también la cobertura más alta: pertenecen a las especies más abundantes de la muestra. Un contig de varios Mb en un suelo puede ser casi un cromosoma completo.

```bash
awk -F'\t' '!/^#/ && $4=="Y"' 04_ensamblaje/M3_P1_flye/assembly_info.txt | wc -l

awk -F'\t' '!/^#/ && $4=="Y"' 04_ensamblaje/M3_P1_flye/assembly_info.txt | sort -t$'\t' -k2,2nr | head -n 10 | cut -f 1-4
```

> **Comentario:**
> - **Comando:** el primero cuenta los contigs circulares (columna 4 = `Y`); el segundo lista los 10 más largos.
> - **Qué revisar en la salida:** en un metagenoma, un contig circular de 1 a 200 kb suele ser un **plásmido** o un **genoma de fago** completo; uno de varios Mb, un cromosoma cerrado. Anote los nombres de estos contigs: en la sección 14 verá si MOB-suite los reconoce como plásmidos.


**Ejemplo con MC3 — contigs largos y circulares:**

```bash
grep -v "^#" 04_ensamblaje/MC3_flye/assembly_info.txt | sort -t$'\t' -k2,2nr | head -n 10 | cut -f 1-4

awk -F'\t' '!/^#/ && $4=="Y"' 04_ensamblaje/MC3_flye/assembly_info.txt | wc -l

awk -F'\t' '!/^#/ && $4=="Y"' 04_ensamblaje/MC3_flye/assembly_info.txt | sort -t$'\t' -k2,2nr | head -n 10 | cut -f 1-4

contig_18       3408529 44      N
contig_25       2042685 40      Y
contig_93       1574514 11      N
contig_17       1108055 10      N
contig_7        819557  11      N
contig_92       781584  10      N
contig_33       653184  13      N
contig_6        571141  8       N
contig_94       503307  11      N
contig_3        449123  6       N

7

contig_25       2042685 40      Y
contig_72       42929   4       Y
contig_141      39155   13      Y
contig_146      37364   58      Y
contig_54       26491   5       Y
contig_143      7532    7       Y
contig_71       3074    3       Y
```

> **Comentario (MC3):**
> - Los dos contigs mayores (3,4 y 2,0 Mb) tienen la cobertura más alta (44x y 40x): son las especies más abundantes. `contig_25`, de 2,04 Mb, es **circular**: un cromosoma bacteriano completo, del tamaño de un genoma de *Leuconostoc* (~2 Mb).
> - Los otros 6 contigs circulares miden de 3 a 43 kb: candidatos a plásmidos o fagos. `contig_141` y `contig_146` se confirman como plásmidos en la sección 14.

Repita los tres comandos con `1R4`.

### Ensamblaje con metaMDBG (nanoMDBG)

metaMDBG ensambla en un grafo de De Bruijn construido sobre *minimizers* (k-meros representativos), no sobre bases. Desde la versión 1.1 incluye **nanoMDBG**, con una corrección de errores pensada para lecturas Nanopore R10 (`--in-ont`). En su publicación (Nature Communications, 2026) recuperó hasta el doble de MAGs de alta calidad que metaFlye en un suelo de 400 Gb.

```bash
conda activate metamdbg

metaMDBG asm --out-dir 04_ensamblaje/M3_P1_metamdbg --in-ont 02_lecturas/M3_P1_final.fastq.gz --threads 10

gunzip -c 04_ensamblaje/M3_P1_metamdbg/contigs.fasta.gz > 04_ensamblaje/M3_P1_metamdbg.fasta
```

> **Comentario:** `--in-ont` indica lecturas Nanopore; `--out-dir`, la carpeta de salida. metaMDBG escribe los contigs comprimidos (`contigs.fasta.gz`); `gunzip -c` los descomprime con un nombre corto. Repita con su segunda muestra.

**Ejemplo con MC3 — resumen final de metaMDBG:**

```bash
metaMDBG asm --out-dir 04_ensamblaje/MC3_metamdbg --in-ont 02_lecturas/MC3_final.fastq.gz --threads 10

Multi-k pass: 80/80
Derep small contigs
Removing overlaps and duplication
Constructing base-space contigs

        Run time:                   2min 52sec
        Peak memory:                1.04719 GB
        Assembly length:            20021754
        Contigs N50:                738637
        Nb contigs:                 138
        Nb Contigs (>1Mb):          4
        Nb circular contigs (>1Mb): 2
```

```bash
grep ">" 04_ensamblaje/MC3_metamdbg.fasta | head -n 3

>ctg3 length=7360 coverage=2.92 circular=no
>ctg6 length=9850 coverage=5.10 circular=no
>ctg16 length=14210 coverage=2.59 circular=no
```

> **Comentario (MC3):**
> - `Multi-k pass: 80/80`: metaMDBG repite el ensamblaje con k crecientes; los k pequeños recuperan especies poco abundantes y los grandes resuelven repeticiones.
> - En 2 min 52 s (la mitad que Flye) y con 1 GB de RAM: 138 contigs, 20,0 Mb, 4 contigs mayores de 1 Mb y **2 cromosomas circulares** de más de 1 Mb (Flye cerró 1).
> - Cada encabezado indica la longitud, la cobertura y si el contig es circular (`circular=yes`).

### Métricas con QUAST

```bash
conda activate shotgun

quast.py -m 1000 -t 10 -o 04_ensamblaje/quast 04_ensamblaje/M3_P1_assembly.fasta 04_ensamblaje/M3_P1_metamdbg.fasta 04_ensamblaje/1R4_assembly.fasta 04_ensamblaje/1R4_metamdbg.fasta

cat 04_ensamblaje/quast/report.txt
```

**Ejemplo con MC3:**

```bash
cat 04_ensamblaje/quast/report.txt

Assembly                    MC3_flye   MC3_metamdbg
# contigs (>= 0 bp)         132        138         
# contigs (>= 10000 bp)     111        107         
# contigs (>= 50000 bp)     53         46          
# contigs                   132        138         
Largest contig              3408529    3408541     
Total length                20625210   20021754    
GC (%)                      48.55      48.81       
N50                         653184     562263      
N90                         78667      83182       
auN                         1143930.7  1113292.2   
L50                         7          8           
L90                         47         42          
# N's per 100 kbp           0.00       0.00        
```

> **Comentario:**
> - QUAST compara los cuatro ensamblajes (dos ensambladores × dos muestras) en una tabla, como en la Semana 05.
> - **MC3:** los dos ensamblajes son muy parecidos (20 Mb, contig mayor de 3,4 Mb). Flye tiene mayor N50 (653 frente a 562 kb) y metaMDBG, mejor N90 (83 frente a 79 kb). Por contigüidad no hay un ganador claro; la diferencia aparece en metaQUAST y en el binning.

### Comparación con genomas de referencia (metaQUAST)

Se usan cinco genomas de referencia, elegidos a partir de los perfiles 16S de los tres ambientes del curso:

| Referencia | Accesión | Ambiente |
|---|---|---|
| *Exiguobacterium acetylicum* | GCF_057834725.1 | Masato comercial |
| *Leuconostoc mesenteroides* | GCF_000014445.1 | Masato comercial y tradicional |
| *Streptococcus salivarius* | GCF_000253315.1 | Masato tradicional |
| *Gaiella occulta* F2-233ᵀ | GCF_003351045.1 | Suelo de lomas |
| *Ca.* Koribacter versatilis Ellin345 | GCF_000014005.1 | Rizosfera de arándano |

```bash
metaquast.py -m 1000 -t 10 -r /data/2026_2/metagenomics/shotgun/references/ -o 04_ensamblaje/metaquast 04_ensamblaje/M3_P1_assembly.fasta 04_ensamblaje/M3_P1_metamdbg.fasta 04_ensamblaje/1R4_assembly.fasta 04_ensamblaje/1R4_metamdbg.fasta

cat 04_ensamblaje/metaquast/summary/TXT/Genome_fraction.txt
```

> **Comentario:** `-r` indica la carpeta con los genomas de referencia. metaQUAST alinea los contigs contra cada uno y calcula, entre otras métricas, la **fracción del genoma** (`Genome fraction`): qué porcentaje de cada referencia quedó cubierto por los contigs.

**Ejemplo con MC3:**

```bash
cat 04_ensamblaje/metaquast/summary/TXT/Genome_fraction.txt

Assemblies                  MC3_flye  MC3_metamdbg
Exiguobacterium_acetylicum  0.263     0.237       
Gaiella_occulta             0.012     0.012       
Koribacter_versatilis       0.009     0.009       
Leuconostoc_mesenteroides   91.451    91.012      
Streptococcus_salivarius    0.466     0.452       
```

```bash
grep -E "Assembly|misassemblies|Duplication|mismatches|indels|Largest alignment" 04_ensamblaje/metaquast/combined_reference/report.txt

Assembly                     MC3_flye      MC3_metamdbg 
# misassemblies              55            36           
# misassembled contigs       11            5            
# local misassemblies        41            22           
Duplication ratio            1.409         1.174        
# mismatches per 100 kbp     2654.49       2087.67      
# indels per 100 kbp         236.65        244.40       
Largest alignment            519773        552869       
```

> **Comentario (MC3):**
> - **Fracción del genoma:** el 91 % del genoma de *Leuconostoc mesenteroides* está en los contigs de los dos ensambladores. Las otras referencias quedan por debajo del 0,5 %: *Exiguobacterium* no se ensambló, lo que coincide con Kraken2 (0,07 %) y contradice el 16S (~50 %).
> - Las fracciones de *Gaiella* y *Koribacter* (~0,01 %) corresponden a genes muy conservados (por ejemplo, rRNA), no a esos organismos. En los suelos espere fracciones bajas para todas las referencias: las cepas del suelo no son las de las bases de datos.
> - **Errores de ensamblaje:** metaMDBG tiene menos ensamblajes erróneos (36 frente a 55), menos contigs con errores (5 frente a 11) y menos duplicación (1,17 frente a 1,41: Flye ensambló algunas regiones dos veces). Aquí metaMDBG es más preciso.
> - Los ~2 000 *mismatches* por 100 kb no son errores del ensamblaje: la cepa del masato y la cepa de referencia de *L. mesenteroides* difieren en ~2 % de su secuencia.

> **Para profundizar (opcional):** abra `04_ensamblaje/M3_P1_flye/assembly_graph.gfa` en Bandage, como en la Semana 05. El grafo de un metagenoma es un conjunto de muchos componentes desconectados, uno o varios por especie.

## 8. Binning y evaluación de MAGs

El *binning* agrupa los contigs que probablemente provienen del mismo genoma. Cada grupo (*bin*) que pasa los criterios de calidad se reporta como un **MAG** (*Metagenome-Assembled Genome*). MetaBAT2 usa dos señales: la **composición** de cada contig (frecuencia de tetranucleótidos, característica de cada genoma) y su **cobertura** (los contigs de una misma especie tienen una profundidad parecida).

### Alinear las lecturas contra los contigs

```bash
minimap2 -ax map-ont -t 10 04_ensamblaje/M3_P1_assembly.fasta 02_lecturas/M3_P1_final.fastq.gz | samtools sort -@ 4 -o 05_binning/M3_P1.sorted.bam -

samtools index 05_binning/M3_P1.sorted.bam
```

> **Comentario:**
> - `minimap2 -ax map-ont`: alinea las lecturas de la muestra contra **su propio ensamblaje**.
> - `samtools sort -@ 4 -o ... -`: ordena los alineamientos por posición y los guarda en formato BAM (binario). `-@ 4` son hilos adicionales; `-` indica que la entrada viene de la tubería.
> - `samtools index`: crea el índice (`.bai`) que necesitan los programas siguientes. En la guía anterior el comando tenía `-@` sin número, lo que da error.

```bash
samtools flagstat -@ 4 05_binning/M3_P1.sorted.bam
```

> **Comentario:**
> - **Qué revisar en la salida:** la línea `primary mapped` indica qué porcentaje de las lecturas se alineó a algún contig. Es una medida de **cuánto de la comunidad quedó representado en el ensamblaje**.
> - En un aislamiento este valor supera el 95 %. En un suelo puede quedar entre 20 y 60 %: el resto de las lecturas viene de especies poco abundantes que no se ensamblaron.


**Ejemplo con MC3 — flagstat (ensamblaje de Flye):**

```bash
samtools flagstat -@ 4 05_binning/MC3_flye.sorted.bam

66264 + 0 in total (QC-passed reads + QC-failed reads)
62239 + 0 primary
2204 + 0 secondary
1821 + 0 supplementary
65663 + 0 mapped (99.09% : N/A)
61638 + 0 primary mapped (99.03% : N/A)
```

> **Comentario (MC3):**
> - El **99,03 %** de las lecturas se alineó a algún contig: casi toda la comunidad del masato quedó en el ensamblaje. En los suelos este valor será mucho menor.

### Calcular la cobertura de cada contig

```bash
jgi_summarize_bam_contig_depths --outputDepth 05_binning/M3_P1_depth.txt 05_binning/M3_P1.sorted.bam

head -n 5 05_binning/M3_P1_depth.txt
```

> **Comentario:** la tabla tiene una fila por contig con su nombre (`contigName`), su longitud (`contigLen`), la profundidad media en todas las muestras (`totalAvgDepth`) y, para el BAM, la profundidad (`M3_P1.sorted.bam`) y su varianza.

### Agrupar los contigs con MetaBAT2

```bash
metabat2 -m 1500 -t 10 -i 04_ensamblaje/M3_P1_assembly.fasta -a 05_binning/M3_P1_depth.txt -o 05_binning/M3_P1_bins/M3_P1

ls 05_binning/M3_P1_bins
```

> **Comentario:**
> - `-m 1500`: longitud mínima de contig para entrar al binning (1 500 pb es el mínimo que acepta MetaBAT2). Los contigs más cortos no tienen una señal de tetranucleótidos confiable.
> - `-i` y `-a`: el ensamblaje y la tabla de coberturas.
> - `-o 05_binning/M3_P1_bins/M3_P1`: carpeta y prefijo de los bins (`M3_P1.1.fa`, `M3_P1.2.fa`...).
> - **Qué revisar en la salida:** el número de bins. Con una sola muestra, MetaBAT2 solo cuenta con una cobertura por contig, y con ~1 Gb de lecturas de suelo, **es normal obtener pocos bins, o ninguno**. Si `ls` no muestra archivos, no se pudo formar ningún bin con los contigs disponibles; anótelo y continúe con la sección 9.


**Ejemplo con MC3 — MetaBAT2:**

```bash
metabat2 -m 1500 -t 10 -i 04_ensamblaje/MC3_flye.fasta -a 05_binning/MC3_flye_depth.txt -o 05_binning/MC3_flye_bins/MC3_flye

MetaBAT 2 (v2.12.1) using minContig 1500, minCV 1.0, minCVSum 1.0, maxP 95%, minS 60, and maxEdges 200. 
7 bins (16601567 bases in total) formed.
```

> **Comentario (MC3):**
> - Con el ensamblaje de Flye se formaron 7 bins que suman 16,6 Mb (80 % del ensamblaje). Con el de metaMDBG, 6 bins y 18,7 Mb (93 %). En el suelo M3_P1, MetaBAT2 no formó ningún bin.

### Evaluar los bins con CheckM2

En la Semana 05 se evaluó el genoma con CheckM, que estima la completitud con genes marcadores del linaje del organismo. Con un aislamiento de género conocido funciona bien. Los bins de un suelo, en cambio, suelen venir de linajes poco representados en las bases de datos, y CheckM termina evaluándolos con los pocos marcadores generales de *Bacteria*. **CheckM2** no depende de marcadores de un linaje: predice los genes de cada bin, los anota con DIAMOND contra UniRef100/KEGG y estima la completitud y la contaminación con modelos de aprendizaje automático, entrenados con genomas a los que se les quitaron o agregaron fragmentos. Rinde mejor en linajes nuevos y en genomas reducidos, y usa mucha menos memoria.

```bash
conda activate checkm

checkm2 --version
```

> **Comentario:** CheckM2 está en el mismo ambiente que CheckM (`checkm`). Anote la versión para la bitácora.

```bash
checkm2 predict --threads 10 --input 05_binning/M3_P1_bins --extension .fa --database_path /data/db/checkm2/CheckM2_database/uniref100.KO.1.dmnd --output-directory 05_binning/M3_P1_checkm2
```

> **Comentario:**
> - `predict`: evalúa la calidad de los bins.
> - `--input` y `--extension .fa`: carpeta de los bins y extensión de sus archivos.
> - `--database_path`: base DIAMOND de CheckM2 instalada en el servidor.
> - `--output-directory`: carpeta de salida. El resultado principal es `quality_report.tsv`.
> - Si MetaBAT2 no produjo ningún bin, este comando termina con un error porque no encuentra archivos `.fa`; en ese caso no hay nada que evaluar.

```bash
LC_ALL=C awk -F'\t' -v OFS='\t' 'NR==1{for(i=1;i<=NF;i++) c[$i]=i; print "Bin", "Completitud", "Contaminacion", "Modelo", "Tamano_pb", "N50", "Calidad_MIMAG"; next} {comp=$c["Completeness"]; cont=$c["Contamination"]; q=(comp>=90 && cont<5) ? "alta" : ((comp>=50 && cont<10) ? "media" : "baja"); print $c["Name"], comp, cont, $c["Completeness_Model_Used"], $c["Genome_Size"], $c["Contig_N50"], q}' 05_binning/M3_P1_checkm2/quality_report.tsv | column -t -s $'\t'
```

> **Comentario:**
> - **Comando:** `awk` ubica las columnas de `quality_report.tsv` por su nombre y clasifica cada bin según el estándar MIMAG que vio en la Semana 05: **alta calidad** con completitud ≥ 90 % y contaminación < 5 %; **calidad media** con completitud ≥ 50 % y contaminación < 10 %; el resto, **baja calidad**.
> - **Qué revisar en la salida:**
>   - `Completitud` y `Contaminacion`: las estimaciones de CheckM2, en porcentaje.
>   - `Modelo`: CheckM2 tiene dos modelos. El **general** (*Gradient Boost*) sirve para bins de linajes bien representados en sus datos de entrenamiento; el **específico** (*Neural Network*), para linajes nuevos o con genomas reducidos. CheckM2 elige uno por bin según qué tan parecido es a los genomas de entrenamiento.
>   - `Tamano_pb` y `N50`: tamaño del bin y N50 de sus contigs. Un bin de 4 Mb con N50 de 15 kb está formado por cientos de contigs.
> - A diferencia de CheckM, CheckM2 **no asigna un linaje** ni calcula la heterogeneidad de cepa. Para saber a qué taxón pertenece un MAG, use GTDB skani (abajo).
> - Un bin con contaminación alta junta contigs de varias especies; uno con completitud baja es un fragmento de genoma. Solo los bins de calidad media o alta se reportan como MAGs.


**Ejemplo con MC3 — CheckM2 con los bins de los dos ensambladores:**

```bash
LC_ALL=C awk ... 05_binning/MC3_flye_checkm2/quality_report.tsv | column -t -s $'\t'

Bin         Completitud  Contaminacion  Modelo                           Tamano_pb  N50      Calidad_MIMAG
MC3_flye.1  99.98        7.34           Neural Network (Specific Model)  2112418    2042685  media
MC3_flye.2  5.76         0.0            Neural Network (Specific Model)  247236     78667    baja
MC3_flye.3  21.26        0.11           Neural Network (Specific Model)  727904     61501    baja
MC3_flye.4  86.26        0.38           Neural Network (Specific Model)  2496897    149805   media
MC3_flye.5  100.0        0.29           Neural Network (Specific Model)  6282030    819557   alta
MC3_flye.6  100.0        0.67           Neural Network (Specific Model)  3508145    3408529  alta
MC3_flye.7  26.11        0.0            Neural Network (Specific Model)  1226937    408409   baja
```

```bash
LC_ALL=C awk ... 05_binning/MC3_metamdbg_checkm2/quality_report.tsv | column -t -s $'\t'

Bin             Completitud  Contaminacion  Modelo                           Tamano_pb  N50      Calidad_MIMAG
MC3_metamdbg.1  100.0        0.04           Neural Network (Specific Model)  6194662    738637   alta
MC3_metamdbg.2  99.99        0.75           Neural Network (Specific Model)  1946976    1946976  alta
MC3_metamdbg.3  95.83        0.09           Neural Network (Specific Model)  4650190    416200   alta
MC3_metamdbg.4  83.05        0.26           Neural Network (Specific Model)  2259739    147727   media
MC3_metamdbg.5  8.35         0.0            Neural Network (Specific Model)  207733     178493   baja
MC3_metamdbg.6  100.0        0.58           Neural Network (Specific Model)  3408541    3408541  alta
```

> **Comentario (MC3):**
> - **Flye:** 2 bins de alta calidad (completitud ≥ 90 %, contaminación < 5 %) y 2 de calidad media. `MC3_flye.1` tiene 99,98 % de completitud pero 7,34 % de contaminación: es el cromosoma circular de 2,04 Mb (`contig_25`) más contigs de otra especie que MetaBAT2 le añadió por error.
> - **metaMDBG:** **4 bins de alta calidad** y 1 de calidad media. `MC3_metamdbg.2` es un solo contig de 1,95 Mb, completo al 99,99 %: un genoma cerrado. `MC3_metamdbg.6` es otro contig único de 3,4 Mb, completo al 100 %.
> - Con los mismos datos, metaMDBG produjo el doble de MAGs de alta calidad que Flye, como reporta su publicación.
> - Los bins de 6,2 Mb (`MC3_flye.5`, `MC3_metamdbg.1`) son grandes para una bacteria láctica; por su tamaño corresponden al genoma de *Pseudomonas*.
> - CheckM2 usó el modelo específico (*Neural Network*) en todos los bins. La calidad **alta** según MIMAG exige además los rRNA 5S, 16S y 23S y al menos 18 tipos de tRNA: verifíquelo anotando cada MAG con Bakta (sección 9).

**Repita la sección 8 con el ensamblaje de metaMDBG** (`04_ensamblaje/M3_P1_metamdbg.fasta`), cambiando `M3_P1` por `M3_P1_metamdbg` en los nombres de salida (cree antes la carpeta con `mkdir -p 05_binning/M3_P1_metamdbg_bins`), y compare el número y la calidad de los bins.

Repita la sección 8 con `1R4` (cambie el nombre de la muestra en todos los archivos).

> **Para profundizar (opcional):** si obtuvo un MAG de calidad media o alta, descárguelo y clasifíquelo en GTDB skani (https://gtdb.ecogenomic.org/tools/skani), como en la Semana 05. Compare el resultado con los géneros dominantes de Kraken2 y del 16S.

> **Punto de control:** ¿Cuántos bins obtuvo en cada muestra y cuántos califican como MAG? ¿Qué porcentaje de las lecturas se alineó al ensamblaje? Explique por qué un suelo, con la misma cantidad de datos que un aislamiento, produce tan pocos genomas recuperables.

### De los bins a los MAGs: caracterización de cada genoma

Un bin de calidad media o alta (CheckM2: completitud ≥ 50 % y contaminación < 10 %) se reporta como **MAG** y se trata como el genoma de un aislamiento: se le aplica lo que hizo en las **Semanas 05 y 06**. En resumen, para cada MAG:

1. **Separe los MAGs.** Copie los bins que cumplen el criterio a una carpeta propia (`05_binning/MAGs/`) y obtenga sus estadísticas con `seqkit stats -a` (número de contigs, tamaño, N50, GC).
2. **Asigne la especie (Semana 05, sección 7).** Descargue cada MAG y cárguelo en la herramienta ANI de GTDB (skani). Un ANI ≥ 95 % con un genoma tipo indica la misma especie. Compare el resultado con los géneros que dio Kraken2 y con el 16S de la Semana 13.
3. **Anote el MAG con Bakta (Semana 06, sección 2).** Use el **modo genoma**, sin `--meta`, porque un MAG representa a un solo organismo. Indique el género que obtuvo en el paso anterior:
   ```bash
   conda activate bakta

   bakta --output 05_binning/MAGs/MC3_metamdbg.2_bakta --prefix MC3_metamdbg.2 --locus-tag MC3MD2 --genus Leuconostoc --keep-contig-headers --threads 10 05_binning/MAGs/MC3_metamdbg.2.fa
   ```
   > El nombre del bin y el género son un ejemplo: en MC3, `MC3_metamdbg.2` es un contig circular de 1,95 Mb, del tamaño de un genoma de *Leuconostoc*. Confírmelo con el ANI.
4. **Complete la calidad MIMAG.** CheckM2 solo estima completitud y contaminación. Para que un MAG sea de **alta calidad**, MIMAG exige además los genes rRNA **5S, 16S y 23S** y tRNA para **al menos 18 aminoácidos**. Revíselos en la tabla de Bakta (`grep -w rRNA` y `grep -w tRNA` sobre el `.tsv`). En los MAGs suelen faltar los rRNA: el operón ribosomal se repite en el genoma, queda en contigs cortos con otra cobertura y MetaBAT2 no lo asigna al bin.
5. **Analícelo como en la Semana 06,** según el interés de su muestra:
   - **Rasgos PGP:** búsqueda dirigida y PGPg_finder (sección 7 de la Semana 06).
   - **Resistencia y virulencia:** ResFinder o RGI y ABRicate (sección 10).
   - **Plásmidos:** MOB-suite (sección 11). Tenga en cuenta que los plásmidos casi nunca quedan dentro de un bin, porque su cobertura difiere de la del cromosoma.
   - **Metabolitos secundarios:** antiSMASH con el GenBank del MAG (sección 9).
6. **Compare con genomas de referencia (opcional):** OrthoVenn3 con el proteoma del MAG y las cepas de su especie (sección 12 de la Semana 06).

> **Comentario:** la diferencia con las Semanas 05 y 06 está en el origen del genoma, no en las herramientas. Un MAG es un **consenso de la población** de esa especie en la muestra: puede faltarle parte del genoma (completitud < 100 %), llevar contigs de otra especie (contaminación) y no incluir plásmidos ni elementos móviles. Indíquelo al interpretar cualquier ausencia: que un gen no esté en el MAG no prueba que la bacteria no lo tenga.

## 9. Anotación de los contigs con Bakta

```bash
conda activate bakta

echo $BAKTA_DB
```

> **Comentario:** igual que en la Semana 06: al activar el entorno se define `$BAKTA_DB` con la ruta de la base de datos completa.

```bash
bakta --meta --output 06_bakta/M3_P1_bakta --prefix M3_P1 --locus-tag M3P1 --keep-contig-headers --min-contig-length 1000 --skip-sorf --skip-plot --threads 10 04_ensamblaje/M3_P1_assembly.fasta
```

> **Comentario:**
> - `--meta`: modo metagenoma. Pyrodigal predice los genes con modelos precalculados, en vez de entrenarse con la secuencia de entrada como haría con un genoma; un metagenoma mezcla genomas con distinto uso de codones y no sirve para entrenar.
> - `--locus-tag M3P1`: prefijo de los genes (`M3P1_00005`...). Debe empezar con letra y tener solo letras mayúsculas y números: para `1R4` use, por ejemplo, `AR1R4`.
> - `--keep-contig-headers`: conserva los nombres de Flye (`contig_1`, `contig_25`...), para cruzar la anotación con `assembly_info.txt`, MOB-suite y antiSMASH.
> - `--min-contig-length 1000`: no anota contigs menores de 1 000 pb.
> - `--skip-sorf` y `--skip-plot`: omiten la búsqueda de marcos de lectura cortos y el mapa circular. En la Semana 06 la búsqueda de sORF evaluó más de 84 000 candidatos para un solo genoma sin dejar ninguno; en un metagenoma solo alargaría la ejecución. Un mapa circular de miles de contigs no se puede leer.
> - Tarda bastante más que con un aislamiento: el metagenoma tiene varias veces más genes.

```bash
bakta --meta --output 06_bakta/1R4_bakta --prefix 1R4 --locus-tag AR1R4 --keep-contig-headers --min-contig-length 1000 --skip-sorf --skip-plot --threads 10 04_ensamblaje/1R4_assembly.fasta
```

### Resumen de la anotación

```bash
cat 06_bakta/M3_P1_bakta/M3_P1.txt
```

> **Comentario:**
> - **Qué revisar en la salida:** el mismo resumen de la Semana 06 (longitud, número de contigs, GC, N50, densidad codificante, tRNA, rRNA, CDS, proteínas hipotéticas).
> - Compare con el genoma `m01` de la Semana 06:
>   - El **porcentaje de proteínas hipotéticas** será mucho mayor que el 6,9 % de `m01`: la mayoría de las bacterias del suelo no está cultivada ni descrita.
>   - Habrá muchos **rRNA y tRNA parciales**, porque los operones ribosomales, que se repiten en el genoma, suelen quedar en los extremos de los contigs.
>   - El **GC** es un promedio de toda la comunidad.


**Ejemplo con MC3 — resumen de Bakta:**

```bash
cat 06_bakta/MC3_bakta/MC3.txt

Sequence(s):
Length: 20625210
Count: 132
GC: 48.6
N50: 653184
N90: 78667
N ratio: 0.0
coding density: 88.2

Annotation:
tRNAs: 369
tmRNAs: 5
rRNAs: 82
ncRNAs: 114
ncRNA regions: 203
CRISPR arrays: 1
CDSs: 19747
pseudogenes: 384
hypotheticals: 1887
sORFs: 0
gaps: 0
oriCs: 6
oriVs: 0
oriTs: 0
```

> **Comentario (MC3):**
> - Bakta tardó 22 min (el paso más largo con el masato) y anotó 19 747 CDS: unos cuatro genomas bacterianos.
> - **5 tmRNA y 6 oriC:** cada bacteria tiene un tmRNA y un origen de replicación cromosómico, así que hay al menos 5 genomas en el ensamblaje.
> - Proteínas hipotéticas: 1 887 de 19 747 (9,6 %), cerca del 6,9 % del *Vibrio* de la Semana 06. Las bacterias del masato están bien representadas en las bases de datos; en un suelo este porcentaje será mucho mayor.
> - 1 sistema CRISPR con 12 espaciadores.

```bash
grep -v "^#" 06_bakta/M3_P1_bakta/M3_P1.tsv | cut -f 2 | sort | uniq -c

grep -c "hypothetical protein" 06_bakta/M3_P1_bakta/M3_P1.tsv
```

> **Comentario:** mismos comandos de la Semana 06: el primero cuenta los elementos por tipo y el segundo, las proteínas hipotéticas. Calcule el porcentaje de hipotéticas (hipotéticas / CDS × 100) para las dos muestras.

## 10. Envío de los análisis en línea

Como en la Semana 06, envíe estos trabajos **apenas tenga la anotación de Bakta** y continúe con las secciones 11 a 14 mientras se procesan.

### Preparar los archivos

```bash
conda activate quality

grep -c ">" 06_bakta/M3_P1_bakta/M3_P1.faa 06_bakta/1R4_bakta/1R4.faa

seqkit seq -m 5000 04_ensamblaje/M3_P1_assembly.fasta > 11_antismash/M3_P1_contigs_5kb.fasta

seqkit seq -m 5000 04_ensamblaje/1R4_assembly.fasta > 11_antismash/1R4_contigs_5kb.fasta

seqkit stats 11_antismash/*_contigs_5kb.fasta
```

> **Comentario:**
> - `grep -c ">"`: número de proteínas de cada proteoma. eggNOG-mapper acepta hasta 100 000 secuencias por trabajo; verifique que su proteoma no las supere.
> - `seqkit seq -m 5000`: conserva solo los contigs de 5 000 pb o más. Un clúster biosintético mide de 10 a más de 100 kb, así que los contigs más cortos no pueden contener uno completo y solo agregarían fragmentos sin interpretación. Además, el archivo queda más liviano para subirlo.
> - Descargue con WinSCP los dos `.faa` de `06_bakta/` y los dos `_contigs_5kb.fasta` de `11_antismash/`.

### eggNOG-mapper

Envíe cada proteoma (`M3_P1.faa` y `1R4.faa`) como en la Semana 06: *Protein sequences*, versión recomendada. El servidor admite **un solo trabajo en ejecución por correo**, así que envíe cada muestra desde el correo de un integrante distinto.

<img width="1692" height="1488" alt="image" src="https://github.com/user-attachments/assets/b3133113-da4f-4714-8636-f315a2a63a88" />

**Figura 8.** Formulario de envío de eggNOG-mapper: correo, tipo de entrada *Protein sequences*, archivo `.faa` y versión `v3.0.0-beta6`. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

<img width="1620" height="1290" alt="image" src="https://github.com/user-attachments/assets/86bd4208-e4ff-4a1e-acd5-e8ba2aeaba42" />

**Figura 9.** Página de seguimiento del trabajo (*Running*), con el número de secuencias, la versión y el comando `emapper.py` ejecutado. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

> **Comentario (figuras 8 y 9):** compruebe en la página de seguimiento que el número de secuencias coincide con el de su proteoma (`grep -c ">"`). Un metagenoma tiene varias veces más proteínas que un genoma: con MC3 son 19 747 (el límite es 100 000) y el trabajo tarda más que con `m01`. Copie el comando de *Parameters used* para la metodología de la bitácora.

### antiSMASH

Entre a https://antismash.secondarymetabolites.org/, cargue `M3_P1_contigs_5kb.fasta`, deje *Detection strictness* en `relaxed`, active *All on* en *Extra features* y envíe. Repita con `1R4_contigs_5kb.fasta`.

<img width="3024" height="1437" alt="image" src="https://github.com/user-attachments/assets/682dc1a5-ac17-4e1a-8191-358f13b4a89c" />

**Figura 10.** Formulario de envío de antiSMASH: correo, archivo cargado, nivel de detección `relaxed` y todas las opciones adicionales activadas (*All on*). *(imagen de referencia de la Semana 06, con el genoma `m01`)*

> **Comentario:** en la Semana 06 se cargó el GenBank de Bakta; aquí se carga el FASTA, porque el GenBank de un metagenoma completo es demasiado grande para el servidor. antiSMASH predecirá los genes por su cuenta, así que los identificadores de los genes no serán los de Bakta. Los nombres de los contigs (`contig_N`) sí coinciden, y con eso basta para cruzar la información.

## 11. Anotación funcional: categorías COG y rutas metabólicas de KEGG

```bash
cd ~/metagenomics/shotgun
```

### Distribución de categorías COG

```bash
grep -v "^#" 06_bakta/M3_P1_bakta/M3_P1.tsv | awk -F'\t' '$2=="cds"{n=split($9,a,", "); for(j=1;j<=n;j++) if(a[j] ~ /^COG:[A-Z]+$/){sub("COG:","",a[j]); m=split(a[j],b,""); for(k=1;k<=m;k++) print b[k]}}' | sort | uniq -c | sort -k1,1nr > 07_kegg/M3_P1_cog_counts.txt

grep -v "^#" 06_bakta/1R4_bakta/1R4.tsv | awk -F'\t' '$2=="cds"{n=split($9,a,", "); for(j=1;j<=n;j++) if(a[j] ~ /^COG:[A-Z]+$/){sub("COG:","",a[j]); m=split(a[j],b,""); for(k=1;k<=m;k++) print b[k]}}' | sort | uniq -c | sort -k1,1nr > 07_kegg/1R4_cog_counts.txt

paste 07_kegg/M3_P1_cog_counts.txt 07_kegg/1R4_cog_counts.txt | head -n 15
```

> **Comentario:**
> - Es el mismo comando de la Semana 06, explicado allí paso a paso: extrae la letra de la categoría COG de la columna `DbXrefs` de Bakta y cuenta cuántas proteínas hay en cada categoría. Use la tabla de categorías de la Semana 06 para interpretar las letras.
> - `paste` pone las dos tablas una al lado de la otra; cada una está ordenada por su propio conteo, así que las letras no tienen por qué coincidir fila a fila.
> - Para comparar las dos muestras, convierta los conteos a porcentajes del total de cada muestra (en Excel o R): los metagenomas tienen distinto número de genes. Con esos porcentajes elabore el gráfico de barras de la bitácora.


**Ejemplo con MC3 — categorías COG:**

```bash
cat 07_kegg/MC3_cog_counts.txt | head -n 8

    699 J
    552 E
    517 K
    469 G
    372 R
    295 T
    294 M
    285 C
```

> **Comentario (MC3):**
> - Predominan la traducción (J), el metabolismo de aminoácidos (E), la transcripción (K) y el de carbohidratos (G). La categoría G ocupa el cuarto lugar: es coherente con bacterias lácticas que fermentan los azúcares de la yuca. Bakta asignó 1 755 KO distintos.

### KO de cada proteína (Bakta)

```bash
grep -v "^#" 06_bakta/M3_P1_bakta/M3_P1.tsv | awk -F'\t' '{n=split($9,a,", "); for(j=1;j<=n;j++) if(a[j] ~ /^KEGG:K[0-9]+$/){sub("KEGG:","",a[j]); print $6"\t"a[j]}}' > 07_kegg/M3_P1_ko_bakta.txt

cut -f 2 07_kegg/M3_P1_ko_bakta.txt | sort -u | wc -l
```

> **Comentario:** mismo comando de la Semana 06: extrae el locus tag y el KO de la tabla de Bakta en el formato de dos columnas que acepta KEGG Mapper. El segundo comando cuenta los KO distintos. Repita con `1R4`.

### KO de cada proteína (eggNOG-mapper)

<img width="1423" height="1010" alt="image" src="https://github.com/user-attachments/assets/d7ebcd80-35c6-4f71-ab11-48173fd74c7b" />

**Figura 11.** Página de resultados de eggNOG-mapper. Descargue *Functional annotations* (`query.emapper.annotations`) y renómbrelo con el nombre de su muestra. *(imagen de referencia de la Semana 06, con el genoma `m01`)*


Cuando termine el trabajo de eggNOG-mapper, descargue el archivo de anotaciones, súbalo a `07_kegg/` como `M3_P1.emapper.annotations` y extraiga los KO con los comandos de la Semana 06:

```bash
grep -v "^##" 07_kegg/M3_P1.emapper.annotations > 07_kegg/M3_P1_eggnog.tsv

awk -F'\t' 'NR==1{for(i=1;i<=NF;i++) if($i=="KEGG_ko") c=i; next} $c!="-" && $c!="" {n=split($c,a,","); for(j=1;j<=n;j++){sub("ko:","",a[j]); print $1"\t"a[j]}}' 07_kegg/M3_P1_eggnog.tsv > 07_kegg/M3_P1_ko.txt

cut -f 2 07_kegg/M3_P1_ko.txt | sort -u | wc -l
```

> **Comentario:** como en la Semana 06, eggNOG-mapper asigna KO a muchas más proteínas que Bakta, porque transfiere la anotación por ortología. Si su trabajo aún no termina, avance con la tabla de Bakta e indique en la bitácora con cuál construyó los mapas.

### Reconstrucción de rutas con KEGG Mapper

Cargue la tabla de KO de cada muestra en KEGG Mapper Reconstruct (https://www.genome.jp/kegg/mapper/reconstruct.html), como en la Semana 06.

<img width="1063" height="1438" alt="image" src="https://github.com/user-attachments/assets/4dcb0358-cb11-4c7c-8581-a1dbe9bd159e" />

**Figura 12.** Pestaña *Pathway* de KEGG Mapper Reconstruct, con el número de KO en cada ruta. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

> **Comentario:**
> - Registre las 10 rutas con más KO de cada muestra (excluya las rutas generales *Metabolic pathways*, *Biosynthesis of secondary metabolites*, *Microbial metabolism in diverse environments* y *Carbon metabolism*, que reúnen cientos de KO de otras rutas). Son las **rutas más abundantes** que pide la bitácora.
> - Recuerde lo visto en la Semana 06: que una ruta aparezca no significa que esté completa. Revise la pestaña *Module*.
> - **Diferencia con un aislamiento:** en un metagenoma, un módulo completo puede estar formado por genes de **especies distintas**. Indica que la comunidad tiene la capacidad, no que un organismo la tenga.
> - Rutas de interés para el rizobioma: metabolismo del nitrógeno (map00910), del metano (map00680), del azufre (map00920), de fosfonatos (map00440), del triptófano (map00380), biosíntesis de sideróforos (map01053), sistema de dos componentes (map02020), quimiotaxis (map02030) y formación de biopelículas (map02025).

## 12. Rasgos de promoción del crecimiento vegetal

### Búsqueda dirigida en la anotación de Bakta

```bash
for g in nifH nifD nifK gcd pqqB pqqC pqqD pqqE phoA phoD appA phnC acdS ipdC budA budB budC otsA otsB; do
  awk -F'\t' -v g="$g" '!/^#/ && $2=="cds" && tolower($7)==tolower(g){n++; ids=ids" "$6} END{print g"\t"n+0"\t"ids}' 06_bakta/M3_P1_bakta/M3_P1.tsv
done > 08_pgp/M3_P1_pgp_genes.txt

cat 08_pgp/M3_P1_pgp_genes.txt
```

> **Comentario:**
> - Es el bucle de la Semana 06, con dos cambios: busca en la columna `Gene` de Bakta (columna 7) en lugar de la tabla de eggNOG-mapper, para no depender de la cola del servidor web, y la lista agrega `phoD`, la fosfatasa alcalina más frecuente en suelos. La lista de genes y sus rasgos está en la tabla de la Semana 06.
> - Se retiraron los genes de enterobactina (`ent`), propios de enterobacterias; en un suelo, los sideróforos se buscan mejor con antiSMASH (sección 15).
> - **Qué revisar en la salida:** gen, número de copias y locus tags. En un metagenoma, varias copias de un gen suelen venir de **especies distintas**, no de duplicaciones.
> - Para comparar las dos muestras, normalice: copias del gen por cada 10 000 CDS de la muestra.

Repita con `1R4`.


**Ejemplo con MC3 — búsqueda dirigida (genes con al menos una copia):**

```bash
cat 08_pgp/MC3_pgp_genes.txt | awk '$2>0'

pqqB    2        MC3_001585 MC3_015614
pqqC    2        MC3_001584 MC3_015613
pqqD    3        MC3_001583 MC3_007375 MC3_015612
pqqE    4        MC3_001573 MC3_001582 MC3_015600 MC3_015611
phnC    2        MC3_007911 MC3_016209
budA    6        MC3_003592 MC3_008831 MC3_010986 MC3_011393 MC3_015113 MC3_016758
```

> **Comentario (MC3):**
> - Hay dos operones `pqqBCDE` (biosíntesis del cofactor PQQ), uno en cada uno de dos genomas. Por los contigs, probablemente vienen de *Pseudomonas*. Sin `gcd` (glucosa deshidrogenasa) no hay evidencia de solubilización de fosfato. Las seis copias de `budA` (síntesis de acetoína) son esperables en bacterias lácticas. No aparecen genes de fijación de nitrógeno, ACC desaminasa ni AIA: el masato no es un ambiente asociado a plantas.

### Barrido global con PGPg_finder

```bash
cp 04_ensamblaje/M3_P1_assembly.fasta 08_pgp/genomas/M3_P1.fasta

cp 04_ensamblaje/1R4_assembly.fasta 08_pgp/genomas/1R4.fasta

PGPg_finder -w genome_wf -i 08_pgp/genomas -o 08_pgp/pgpg -t 10 --piden 40 --qcov 70
```

> **Comentario:**
> - Mismo comando y mismos umbrales de la Semana 06. PGPg_finder es un comando global: no hace falta activar un entorno.
> - Cada ensamblaje se trata como un "genoma": PGPg_finder predice sus proteínas y las compara con PLaBAse. El nombre del archivo pasa a ser el nombre de la muestra en las tablas y figuras.
> - A diferencia de la Semana 06, aquí no hay genomas de referencia: el mapa de calor compara **dos comunidades**, una de lomas y otra de rizosfera de arándano (o dos rizosferas, en los grupos 2 y 6).

```bash
cat 08_pgp/pgpg/tables/non-normalized/gene_counts_Lv3.txt
```

> **Comentario:**
> - **Qué revisar en la salida:** las mismas categorías de nivel 3 de la Semana 06, ahora con una columna por muestra. Use las tablas y figuras **normalizadas** (`tables/normalized/` y `figures/normalized/`) para comparar las muestras: los metagenomas tienen distinto número de genes.
> - Recuerde el punto de control de la Semana 06: muchas categorías reúnen funciones generales. Busque **diferencias entre columnas** en una misma fila.

<!-- FIGURA: mapa de calor normalizado Lv3 de PGPg_finder con las dos muestras -->

**Figura 13.** Mapa de calor normalizado de PGPg_finder (nivel 3) de las dos muestras del grupo.

> **Punto de control:** ¿Qué rasgos PGP están mejor representados en la rizosfera de arándano que en el suelo de lomas? ¿Coinciden con los genes de la búsqueda dirigida? Recuerde que el genoma (o metagenoma) indica potencial, no actividad.

## 13. Genes de resistencia y de virulencia

### Genes de resistencia con RGI (CARD)

```bash
cd ~/metagenomics/shotgun/09_resistencia

conda activate resistance

rgi load --card_json /data/db/card/card.json --local
```

> **Comentario:**
> - RGI se ejecuta **dentro** de `09_resistencia`, porque `rgi load --local` crea en la carpeta actual una copia local de la base CARD (`localDB/`), y `rgi main --local` la busca ahí.
> - `rgi load`: carga la base CARD desde el archivo `card.json` del servidor.

```bash
rgi main --input_sequence ../04_ensamblaje/M3_P1_assembly.fasta --output_file M3_P1_rgi --input_type contig --low_quality --local --clean --num_threads 10
```

> **Comentario:**
> - `--input_type contig`: la entrada son contigs; RGI predice los genes con Prodigal.
> - `--low_quality`: usa la predicción de genes para contigs cortos o fragmentados, adecuada para un metagenoma (detecta genes incompletos en los extremos de los contigs).
> - `--local`: usa la base cargada en `localDB/`.
> - `--clean`: borra los archivos temporales.
> - Genera `M3_P1_rgi.txt` (tabla) y `M3_P1_rgi.json`.

```bash
awk -F'\t' -v OFS='\t' 'NR==1{for(i=1;i<=NF;i++) c[$i]=i} {print $c["Contig"], $c["Cut_Off"], $c["Best_Hit_ARO"], $c["Best_Identities"], $c["Drug Class"]}' M3_P1_rgi.txt | column -t -s $'\t' | head -n 30

tail -n +2 M3_P1_rgi.txt | cut -f 6 | sort | uniq -c
```

> **Comentario:**
> - **Comando:** el primero muestra, por cada gen detectado, el contig, la categoría del hallazgo, el gen de CARD más parecido, su porcentaje de identidad y la clase de antibiótico. El segundo quita el encabezado (`tail -n +2`) y cuenta los hallazgos por categoría (columna 6, `Cut_Off`).
> - **Qué revisar en la salida:**
>   - `Cut_Off`: `Perfect` (idéntico a una secuencia de referencia de CARD), `Strict` (supera el umbral de similitud curado para ese gen). Sin la opción `--include_loose`, RGI no reporta los hallazgos `Loose`, de baja similitud.
>   - Muchos hallazgos en suelo serán genes **intrínsecos** de bacterias ambientales (bombas de eflujo, β-lactamasas cromosómicas de *Pseudomonas* o *Stenotrophomonas*, genes de resistencia a glicopéptidos de actinobacterias productoras de antibióticos). El suelo es el reservorio natural de los genes de resistencia: muchos de los que hoy circulan en clínica salieron de él.
>   - Fíjese en qué contig está cada gen y crúcelo con MOB-suite (sección 14).


**Ejemplo con MC3 — RGI (primeras filas):**

```bash
tail -n +2 09_resistencia/MC3_rgi.txt | cut -f 6 | sort | uniq -c

     23 Strict
```

> **Comentario (MC3):**
> - RGI encontró 23 hallazgos, todos `Strict` y ninguno `Perfect`, con identidades de 32 a 80 %: bombas de eflujo (`adeF`, `AbaQ`), genes de vancomicina distantes (`vanY`, `vanT`, típicos de bacterias lácticas, intrínsecamente resistentes a glicopéptidos), `rsmA` y `soxR` de *Pseudomonas*. Ninguno es un gen adquirido idéntico a uno clínico.

Repita `rgi main` y los dos `awk` con `1R4`.

### Genes de virulencia con ABRicate (VFDB)

```bash
cd ~/metagenomics/shotgun

conda activate abricate

abricate --db vfdb --minid 80 --mincov 80 --threads 10 04_ensamblaje/M3_P1_assembly.fasta > 09_resistencia/M3_P1_vfdb.tab

abricate --db vfdb --minid 80 --mincov 80 --threads 10 04_ensamblaje/1R4_assembly.fasta > 09_resistencia/1R4_vfdb.tab

cut -f 2,3,4,6,10,11,14 09_resistencia/M3_P1_vfdb.tab | column -t -s $'\t'

abricate --summary 09_resistencia/M3_P1_vfdb.tab 09_resistencia/1R4_vfdb.tab
```

> **Comentario:**
> - Mismos comandos de la Semana 06. `abricate --summary` con los dos archivos da una fila por muestra, útil para compararlas.
> - **Cómo interpretar:** como se vio en la Semana 06, VFDB se construyó con patógenos y muchos de sus "factores de virulencia" son funciones de colonización (flagelo, quimiotaxis, pili, sideróforos, sistemas de secreción) que también usan las bacterias del suelo y de la rizosfera. Distinga esas funciones de las **toxinas**.
> - Con `--minid 80`, ABRicate solo detecta genes muy parecidos a los de los patógenos de VFDB. En un suelo puede no encontrar nada: una tabla vacía no significa que no haya virulencia, sino que no hay homólogos cercanos.


> **Comentario (MC3):** ABRicate encontró 66 genes de VFDB, todos con 80 a 88 % de identidad con *Pseudomonas aeruginosa* PAO1: flagelo, quimiotaxis, pili tipo IV, alginato, pioverdina (sideróforo) y sistemas de secreción tipo III y VI. Son funciones de colonización y competencia del género *Pseudomonas*, no toxinas. Corresponden a la *Pseudomonas* del masato, que Kraken2 identificó en un 29 % de las lecturas.

## 14. Plásmidos (MOB-suite)

```bash
conda activate mob

mob_recon --infile 04_ensamblaje/M3_P1_assembly.fasta --outdir 10_plasmidos/M3_P1_mob --num_threads 10 --force

cut -f 2 10_plasmidos/M3_P1_mob/contig_report.txt | sort | uniq -c
```

> **Comentario:**
> - Mismo programa de la Semana 06. `cut -f 2` extrae la columna `molecule_type`, y `sort | uniq -c` cuenta cuántos contigs son `chromosome` y cuántos `plasmid`.
> - **Advertencia:** MOB-suite está diseñado para ensamblajes de aislamientos. En un metagenoma, `chromosome` significa solo "no se reconoció como plásmido", y la agrupación de varios contigs en un mismo plásmido (columna `primary_cluster_id`) puede unir contigs de especies distintas. Use los resultados como una lista de **contigs con marcadores plasmídicos** (replicasas y relaxasas).

```bash
cut -f 1,2,3,6,8,10,14,17 10_plasmidos/M3_P1_mob/mobtyper_results.txt | column -t -s $'\t'
```

> **Comentario:** igual que en la Semana 06: tamaño, replicón, relaxasa, movilidad predicha (`conjugative`, `mobilizable` o `non-mobilizable`) y especie del plásmido más parecido de la base de datos.

### Cruzar los plásmidos con los contigs circulares de Flye

```bash
awk -F'\t' 'NR==FNR{if($1!~/^#/ && $4=="Y") circ[$1]=1; next} FNR>1 && $2=="plasmid"{print $5"\t"$6"\t"$3"\t"(($5 in circ) ? "circular" : "lineal")}' 04_ensamblaje/M3_P1_flye/assembly_info.txt 10_plasmidos/M3_P1_mob/contig_report.txt | column -t -s $'\t'
```

> **Comentario:**
> - **Comando:** `awk` lee dos archivos. Mientras lee el primero (`NR==FNR`, `assembly_info.txt` de Flye), guarda los nombres de los contigs circulares. Luego, en el `contig_report.txt` de MOB-suite, imprime los contigs clasificados como plásmido, su tamaño, su grupo y si Flye los circularizó.
> - **Qué revisar en la salida:** un contig que MOB-suite reconoce como plásmido **y** que Flye cerró en círculo es, con mucha probabilidad, un plásmido completo. Los contigs circulares que MOB-suite no reconoce (sección 7) pueden ser plásmidos sin replicón conocido, frecuentes en bacterias ambientales, o genomas de fagos.
> - Revise si alguno de los genes de resistencia de RGI o de virulencia de ABRicate está en un contig plasmídico: un gen en un plásmido movilizable o conjugativo puede transferirse entre especies del suelo.

Repita la sección con `1R4`.


**Ejemplo con MC3 — MOB-suite y contigs circulares:**

```bash
cut -f 1,2,3,6,8,10,14,17 10_plasmidos/MC3_mob/mobtyper_results.txt | column -t -s $'\t'

sample_id       num_contigs  size   rep_type(s)  relaxase_type(s)  mpf_type  predicted_mobility  mash_neighbor_identification
MC3_flye:AA727  1            99616  -            MOBQ              MPF_T     conjugative         Carnobacterium maltaromaticum
MC3_flye:AA585  1            39155  -            MOBF              MPF_T     conjugative         Pseudomonas fragi
MC3_flye:AB136  1            37364  -            -                 -         non-mobilizable     Leuconostoc mesenteroides

contig_141  39155  AA585  circular
contig_146  37364  AB136  circular
contig_9    99616  AA727  lineal
```

> **Comentario (MC3):**
> - Tres plásmidos: dos **conjugativos** (tienen relaxasa y sistema MPF tipo T, y pueden transferirse solos), parecidos a plásmidos de *Carnobacterium maltaromaticum* y *Pseudomonas fragi*, y uno no movilizable de *Leuconostoc mesenteroides*. Dos de ellos coinciden con contigs circulares de Flye: son plásmidos completos.

## 15. Clústeres de metabolitos secundarios (antiSMASH)

Abra el enlace que antiSMASH envió a su correo y revise los resultados de cada muestra, como en la Semana 06.

<img width="3024" height="534" alt="image" src="https://github.com/user-attachments/assets/819d4d1a-3fa3-4a05-abc8-c86252223d2b" />

**Figura 14.** Página de estado del trabajo en antiSMASH; con *results* se abren los resultados. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

<img width="3024" height="1081" alt="image" src="https://github.com/user-attachments/assets/60df35d2-9f4b-4e64-abe4-22b21790f988" />

**Figura 15.** Vista general (*Overview*): regiones por contig, tipo, coordenadas, nivel de confianza y clúster conocido más parecido. *(imagen de referencia de la Semana 06, con el genoma `m01`)* Con un metagenoma la tabla es mucho más larga: hay regiones en muchos contigs, de varias especies.

<img width="3024" height="1253" alt="image" src="https://github.com/user-attachments/assets/8c371536-b5c3-4d72-808a-14b3d01f6e76" />

**Figura 16.** Vista de una región: mapa de genes coloreados por función (biosintéticos centrales en rojo oscuro) y pestaña *Gene overview*. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

<img width="3024" height="1297" alt="image" src="https://github.com/user-attachments/assets/9966c88d-5a15-41b1-97b6-49b4ca06b9f8" />

**Figura 17.** Pestaña *MIBiG comparison*: clústeres de producto conocido más parecidos a la región, con su puntaje de similitud. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

<img width="3024" height="1488" alt="image" src="https://github.com/user-attachments/assets/17f93604-17a5-4a89-bf80-ec5aeac25e54" />

**Figura 18.** Pestaña *ClusterBlast*: regiones parecidas en otros genomas. En un metagenoma sirve para saber **de qué género proviene** cada región, porque el contig no indica a qué organismo pertenece. *(imagen de referencia de la Semana 06, con el genoma `m01`)*

> **Comentario:**
> - Registre, para cada muestra, el número total de regiones y cuántas hay de cada tipo (NRPS, PKS, terpeno, RiPP-like, betalactona, sideróforo/`NRP-metallophore`, `NI-siderophore`...). Para la bitácora, una tabla de conteos por tipo y muestra es más útil que la lista completa.
> - **Regiones en el borde de un contig:** antiSMASH marca como *on contig edge* las regiones que tocan el extremo de un contig. En un metagenoma serán la mayoría: el clúster continúa en un contig que no se ensambló. Son clústeres **incompletos**; cuéntelos aparte.
> - Pocas regiones tendrán un clúster conocido con similitud alta (*High*). Un suelo es una de las mayores fuentes de clústeres biosintéticos aún no caracterizados: una región sin clúster conocido parecido no es un error, sino un candidato a metabolito no descrito.
> - Use *ClusterBlast* en una o dos regiones para ver de qué géneros provienen los clústeres más parecidos (como en la Semana 06 con *Vibrio*). ¿Coinciden con los géneros dominantes de Kraken2?

> **Punto de control:** ¿Qué tipos de clústeres son más frecuentes en el suelo de lomas y cuáles en la rizosfera de arándano? ¿Hay clústeres de sideróforos o de compuestos antimicrobianos (NRPS, PKS, bacteriocinas) que se relacionen con la promoción del crecimiento vegetal o con el antagonismo de fitopatógenos?

## Estructura de carpetas esperada al finalizar (ejemplo con el grupo 1)

```bash
~/metagenomics/shotgun/
├── 01_qc/
│   ├── nanoplot_crudo/                # NanoPlot por muestra (HTML y NanoStats.txt)
│   ├── multiqc_crudo/                 # Reporte conjunto
│   └── seqkit_lecturas.tsv            # Lecturas en cada etapa (chopper, sin humano, final)
├── 02_lecturas/
│   ├── M3_P1_chopper.fastq.gz         # Filtradas por calidad y longitud
│   ├── M3_P1_sin_humano.fastq.gz      # Sin lecturas humanas
│   ├── M3_P1_final.fastq.gz           # Renombradas: entrada de Kraken2, Flye y binning
│   └── 1R4_...                        # Lo mismo para la segunda muestra
├── 03_kraken2/
│   ├── M3_P1.report, 1R4.report       # Reportes de Kraken2 (para Pavian)
│   ├── M3_P1.krona, 1R4.krona
│   └── krona_grupo1.html              # Krona con las dos muestras
├── 04_ensamblaje/
│   ├── M3_P1_flye/, 1R4_flye/         # Salida completa de Flye (assembly_info.txt, flye.log, .gfa)
│   ├── M3_P1_assembly.fasta           # Contigs: entrada de las secciones 8 a 15
│   ├── 1R4_assembly.fasta
│   └── quast/                         # Métricas de los dos ensamblajes
├── 05_binning/
│   ├── M3_P1.sorted.bam (+ .bai)      # Lecturas alineadas a los contigs
│   ├── M3_P1_depth.txt                # Cobertura por contig
│   ├── M3_P1_bins/                    # Bins de MetaBAT2 (.fa)
│   ├── M3_P1_checkm2/                 # Salida de CheckM2 (quality_report.tsv)
│   └── 1R4_...
├── 06_bakta/
│   ├── M3_P1_bakta/                   # M3_P1.faa, .tsv, .gff3, .gbff, .txt
│   └── 1R4_bakta/
├── 07_kegg/
│   ├── *_cog_counts.txt               # Categorías COG
│   ├── *_ko_bakta.txt                 # KO de Bakta
│   ├── *.emapper.annotations          # Resultado de eggNOG-mapper
│   └── *_ko.txt                       # KO de eggNOG-mapper (para KEGG Mapper)
├── 08_pgp/
│   ├── *_pgp_genes.txt                # Búsqueda dirigida
│   ├── genomas/                       # Ensamblajes copiados para PGPg_finder
│   └── pgpg/                          # Tablas y mapas de calor
├── 09_resistencia/
│   ├── localDB/                       # Base CARD local de RGI
│   ├── *_rgi.txt, *_rgi.json          # Genes de resistencia (RGI)
│   └── *_vfdb.tab                     # Genes de virulencia (ABRicate)
├── 10_plasmidos/
│   └── *_mob/                         # contig_report.txt, mobtyper_results.txt
└── 11_antismash/
    └── *_contigs_5kb.fasta            # Contigs ≥ 5 kb enviados a antiSMASH
```


