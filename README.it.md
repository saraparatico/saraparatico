# Sara Paratico

**Biomedical Data Scientist presso IRCCS Policlinico San Donato**

[English version](README.md) · [LinkedIn](https://www.linkedin.com/in/sara-paratico-2a5b44184/)

Sviluppo software e flussi di dati per la ricerca clinica. Lavoro con clinici, genetisti e collaboratori informatici per definire variabili di ricerca, costruire strumenti e verificare che i risultati rispecchino le informazioni cliniche originali. Ho conseguito la laurea magistrale in Ingegneria Biomedica al Politecnico di Milano.

## Ricerca clinica e sviluppo software

Il mio lavoro al Policlinico San Donato si svolge nell'ambito di **PAMP-FA**, uno studio che mira a sviluppare uno score multiparametrico per predire la progressione della fibrillazione atriale. Ho coordinato le attività operative, definendo i protocolli con i clinici e seguendo l'arruolamento dei pazienti e la raccolta dei dati. Lo studio combina anamnesi clinica, biomarcatori, dati genetici, ecocardiografia, registrazioni ECG/Holter e mappaggi elettroanatomici.

Per rendere questi dati utilizzabili nelle analisi statistiche e nel machine learning ho lavorato su diversi aspetti:

- **Mappaggio elettroanatomico.** Ho sviluppato la quantificazione automatica delle aree a basso voltaggio dell'atrio sinistro da mappe CARTO3 e Opal attraverso l'elaborazione di mesh 3D. Ho anche studiato le associazioni con variabili cliniche tramite analisi di regressione esplorative. Da questo lavoro sono nati i miei contributi come prima autrice a Computing in Cardiology 2026 e all'International Congress on Electrocardiology 2026, dove ho ricevuto lo Young Investigator Award (terzo premio). [Leggi il caso studio (in inglese)](https://github.com/saraparatico/eam-analysis-case-studies/blob/main/case-studies/01-low-voltage-area-sampling.md).
- **Piattaforma di ricerca.** Contribuisco a Omics Portal e Chirone, affiancando il collaboratore che ha progettato l'architettura ETL. Sviluppo funzionalità Django/PostgreSQL, documento i dati sorgente e creo datamart e dashboard, comprese visualizzazioni che collegano i quesiti diagnostici ai risultati genetici. Ho anche sviluppato una pagina di monitoraggio della sala operatoria alimentata dai dati del gestionale ospedaliero.
- **Analisi del testo clinico.** Ho sviluppato un sistema di NLP bilingue basato su regole, applicato a oltre 58.000 lettere di dimissione e ai referti delle procedure. Predispongo test e analizzo gli errori di classificazione con i clinici.

In queste attività uso Python, SQL e Git, insieme alla documentazione tecnica e al confronto con i dati sorgente. Ho inoltre sviluppato workflow Selenium a supporto dello studio e distribuito localmente su GPU modelli linguistici medici con MedGemma e Ollama. I repository clinici sono privati.

## Progetti accademici selezionati

| Progetto | Attività e metodi |
| --- | --- |
| [Simulazione del flusso ematico e data assimilation](https://github.com/saraparatico/proceedingsCodes) | Ricerca magistrale sulla stima delle condizioni di ingresso negli aneurismi dell'aorta addominale, con FEniCS e dolfin-adjoint. Ho implementato il solver IPCS, costruito i casi di test sintetici ed eseguito simulazioni parallele con MPI su workstation e risorse HPC remote. |
| [Mano robotica SAPIENS](https://github.com/saraparatico/SAPIENS-project) | Analisi EEG/EMG in un progetto di gruppo studentesco. Il mio lavoro comprende PCA, Random Forest/SVM e classificatori TensorFlow, con cross-validation e ricerca degli iperparametri. I notebook usano anche Plotly per visualizzare la PCA in 3D. |
| [Segmentazione di rene e tumore](https://github.com/saraparatico/KidneyTumourSegmentation) | Progetto del corso di visione biomedica con una U-Net in TensorFlow/Keras, comprendente addestramento, validazione e predizione. |
| [Rilevamento di tubercolosi e polmonite](https://github.com/saraparatico/TB-PneumoniaDetection) | Progetto di gruppo universitario per classificare radiografie del torace come normali, con polmonite o con tubercolosi, usando DenseNet121 e ResNet50V2. Mi sono concentrata soprattutto su data augmentation, testa di classificazione di ResNet50V2 e analisi degli errori. DenseNet121 ha raggiunto un F1 di 0,91 sulla tubercolosi in un test set separato per paziente. |
| [Classificazione multiclasse di serie temporali](https://github.com/saraparatico/MultiClassTimeSeriesClassification) | Progetto di gruppo universitario con reti convoluzionali 1D in TensorFlow/Keras per classificare serie temporali. |

Al NECSTLab ho anche lavorato al deep learning per il recupero di immagini istopatologiche.

## Pubblicazioni

Tutti i lavori elencati, tranne il capitolo FEniCS, fanno parte del progetto PAMP-FA.

### Articolo su rivista e capitolo di libro

- **Paratico, S.**, Munafò, R., Trenti, C., Dyverfeldt, P., Saitta, S., Votta, E. (2026). *Estimation of Optimal Inlet Boundary Conditions for Blood Flow Assessment in Abdominal Aortic Aneurysm Using Variational Data Assimilation.* The FEniCS Project, Springer, pp. 77–88. DOI: [10.1007/978-3-032-17396-6_7](https://doi.org/10.1007/978-3-032-17396-6_7).
- Gjika, M., Sbrollini, A., Caputo, V. L., **Paratico, S.**, Locati, E. T., Burattini, L. (2026). *Freely available genomic datasets for atrial fibrillation research: current resources and analytical pipeline.* Frontiers in Genetics, 17, 1816698. DOI: [10.3389/fgene.2026.1816698](https://doi.org/10.3389/fgene.2026.1816698).

### Atti di conferenza

Computing in Cardiology (CinC) 2026, vol. 53, Madrid, 20–23 settembre 2026, in press:

- **Paratico, S.**, Caputo, V. L., Sirigu, G., Sbrollini, A., Gjika, M., Mortada, M. J., van Dam, P. M., Burattini, L., Locati, E. T., Pappone, C. *Cross-System Comparison of Left Atrial Low-Voltage Area by Electroanatomical Mapping in Atrial Fibrillation.* [Caso studio (in inglese)](https://github.com/saraparatico/eam-analysis-case-studies/blob/main/case-studies/01-low-voltage-area-sampling.md).
- Gjika, M., Sbrollini, A., Caputo, V. L., **Paratico, S.**, Pappone, C., Locati, E. T., Burattini, L. *Optimal Subset of Differentially Expressed Genes for Atrial Fibrillation Identification and Anatomical Origin Localization.*
- Mortada, M. J., Sbrollini, A., Gjika, M., **Paratico, S.**, Caputo, V. L., Pappone, C., Locati, E. T., van Dam, P. M., Burattini, L. *Patient-Specific Left Atrial Mesh Reconstruction from Echocardiographic Views by Hierarchical B-Spline Deformation.*

### Abstract a conferenze

International Congress on Electrocardiology (ICE) 2026, Milano, 2–3 ottobre 2026:

- **Paratico, S.**, Caputo, V. L., Sirigu, G., Sbrollini, A., Gjika, M., Mortada, M. J., van Dam, P. M., Burattini, L., Locati, E. T., Pappone, C. *Catheter Sampling and Cross-System Differences in Left Atrial Low-Voltage Area Quantification.* **Young Investigator Award (terzo premio)**, International Society of Electrocardiology.
- Gjika, M., Sbrollini, A., Caputo, V. L., **Paratico, S.**, Pappone, C., Locati, E. T., Burattini, L. *Identification of Atrial Fibrillation and Its Anatomical Origin Through Differentially Expressed Genes.*
- Mortada, M. J., Sbrollini, A., Gjika, M., **Paratico, S.**, Caputo, V. L., Pappone, C., Locati, E. T., van Dam, P. M., Burattini, L. *Patient-Specific Left Atrial Mesh Reconstruction from Echocardiographic Views by Hierarchical B-Spline Deformation.*
- Caputo, V. L., Frisina, C., Sirigu, G., Carioscia, R., Messina, G. P., **Paratico, S.**, Locati, E. T., Pappone, C. *Disconnection in Remote Monitoring of Cardiac Implantable Electronic Devices: A Real-Life Multi-Platform Assessment.*

Altre conferenze:

- Gjika, M., Sbrollini, A., Caputo, V. L., **Paratico, S.**, Pappone, C., Locati, E. T., Burattini, L. *Renin-Angiotensin Genotype Predicts Atrial Fibrillation Subtype: A Hypertension-Stratified Analysis in a Pilot Cohort.* ESC Cardio Genomics 2026, Monaco di Baviera, 11–12 dicembre 2026, accettato.
<<<<<<< HEAD
- Locati, E. T., Caputo, V. L., **Paratico, S.**, Sbrollini, A., Mortada, M. J., Gjika, M., van Dam, P., Burattini, L., Pappone, C. *Integrated Multimodal AI-Based Modelling to Improve Risk Stratification and Personalized Management of Atrial Fibrillation Following Novel Pulse Field Ablation: the PAMP-FA Project.* Annual Conference of the International Society for Computerized Electrocardiography (ISCE), Tucson, AZ, 23–27 marzo 2026.
=======
- Locati, E. T., Caputo, V. L., **Paratico, S.**, Sbrollini, A., Mortada, M. J., Gjika, M., van Dam, P., Burattini, L., Pappone, C. *Integrated Multimodal AI-Based Modelling to Improve Risk Stratification and Personalized Management of Atrial Fibrillation Following Novel Pulse Field Ablation: the PAMP-FA Project.* Annual Conference of the International Society for Computerized Electrocardiography (ISCE), Tucson, AZ, 23–27 marzo 2026.
>>>>>>> aa765c4c07a1ff355265af5df082075c64e1596f
