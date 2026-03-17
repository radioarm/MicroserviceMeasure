# MicroserviceMeasure

A research tool for measuring and analyzing coupling and modularity in Java-based microservice architectures.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Repository Structure](#repository-structure)
- [Usage](#usage)
    - [Step 1 – Parse Microservice Bytecode (Java)](#step-1--parse-microservice-bytecode-java)
    - [Step 2 – Run Metric Analysis (Python)](#step-2--run-metric-analysis-python)
- [Example Input & Output](#example-input--output)
- [Metrics Reference](#metrics-reference)
- [Replication Guide](#replication-guide)
- [Troubleshooting](#troubleshooting)

---

## Overview

MicroserviceMeasure consists of two components:

1. **Java Parser** (`Parser/`) – Analyzes compiled Java microservice bytecode (`.class` files) to extract structural information (classes, interfaces, methods, fields, and inter-service relations via REST, Feign, or Kafka). Results are written to Excel (`.xlsx`) files.

2. **Python Analysis** (`code/`) – Reads the Excel structure files produced by the parser, computes coupling metrics, and runs three statistical experiments:
    - Spearman rank correlation between metrics
    - Principal Component Analysis (PCA) on metric sets
    - Discriminative power evaluation for each metric

The tool was validated on 15 open-source Java microservice projects.

---

## Prerequisites

### Java (Parser)

- **Java 17** or later ([download](https://adoptium.net/))
- **Apache Maven 3.6+** ([download](https://maven.apache.org/download.cgi))

### Python (Analysis)

- **Python 3.8+**
- Required libraries from requirements.txt

```bash
pip install -r requirements.txt
```

---

## Installation

```bash
# Clone the repository
git clone https://github.com/radioarm/MicroserviceMeasure.git
cd MicroserviceMeasure

# Install Python dependencies
pip install -r code/requirements.txt

# Build the Java parser
cd Parser
mvn clean package -DskipTests
cd ..
```

---

## Repository Structure

```
MicroserviceMeasure/
├── Parser/                         # Java bytecode parser
│   ├── pom.xml                     # Maven build configuration
│   └── src/main/java/
│       ├── Main.java               # Parser entry point
│       ├── fileReaders/            # .java / .class file readers
│       ├── inspectors/             # Bytecode inspectors (class, Feign, Kafka)
│       ├── managers/               # Project & microservice class managers
│       └── utility/                # Excel writer, class finder, transformer
│
├── code/                           # Python metric analysis
│   ├── main.py                     # Analysis entry point
│   ├── measures/                   # Metric implementations
│   │   ├── MQM.py                  # Microservice Quality Metric
│   │   ├── MCI.py                  # Microservice Coupling Index
│   │   ├── CA.py                   # Afferent Coupling
│   │   ├── CE.py                   # Efferent Coupling
│   │   ├── AIS.py                  # Afferent Instability Score
│   │   └── ADS.py                  # Afferent Dependency Score
│   ├── data_reader/                # Excel input readers
│   ├── data_writer/                # Excel & chart output writers
│   ├── experiment/                 # Correlation, PCA, discriminative power
│   └── types/                      # Domain types (Project, Microservice, Class, …)
│
├── data/                           # Input data directory
│   └── <project>/
│       ├── svc_info.txt            # Comma-separated microservice names
│       ├── <project>_structure.xlsx        # Microservice-level relations
│       └── <microservice>_structure.xlsx   # Per-microservice class structure
│
├── data_common/                    # Lists of shared/library microservices per project
│   └── <project>_common.txt
│
└── result/                         # Generated output
    ├── metrics_values/             # Per-project metric spreadsheets
    └── experiments/
        ├── correlation/            # Spearman correlation results & charts
        ├── pca/                    # PCA results
        └── discriminative_power/   # Discriminative power results
```

---

## Usage

### Step 1 – Parse Microservice Bytecode (Java)

The parser inspects compiled `.class` files of a microservice project and outputs Excel structure files used by the Python analysis.

#### 1a. Prepare your data directory

Create a directory for each project you want to analyze. Inside each project directory, place the compiled microservices as sub-directories named after each microservice:

```
/path/to/data/
└── my-project/
    ├── service-a/           # compiled .class files for service-a
    │   └── **/*.class
    └── service-b/
        └── **/*.class
```

#### 1b. Configure the data path

Open `Parser/src/main/java/Main.java` and update the two occurrences of the data path (lines 23 and 37) to point to your data directory:

```java
// Before (Windows path used during development):
ArrayList<String> projectNames = ProjectManager.getProjectNames("C:\\Users\\Kacper\\Desktop\\data\\");

// After (replace with your actual path):
ArrayList<String> projectNames = ProjectManager.getProjectNames("/path/to/data/");
```

Similarly update the path in `processProject()` on line 37.

#### 1c. Run the parser

```bash
cd Parser
mvn clean package -DskipTests
mvn exec:java@run
```

The parser will generate:

- `data/<project>/<microservice>_structure.xlsx` – class-level structure (methods, fields, relations)
- `data/<project>/<project>_structure.xlsx` – microservice-level relations (Feign, Kafka, standard)
- `data/<project>/svc_info.txt` – list of discovered microservice names

### Step 2 – Run Metric Analysis (Python)

Once all structure files are in place, run the Python analysis from the repository root:

```bash
python code/main.py
```

The script will:

1. Read `data/<project>/svc_info.txt` and `data_common/<project>_common.txt` for each project.
2. Load all `*_structure.xlsx` files.
3. Compute coupling metrics for each microservice and microservice pair.
4. Perform Spearman correlation, PCA, and discriminative power experiments.
5. Write results to `result/`.

---

## Example Input & Output

### Input: `data/microservice-recruit/svc_info.txt`

```
pf-outside,pf-resume,pf-message,pf-gateway,pf-recruit,pf-push,pf-consumer,pf-user
```

### Input: per-microservice structure Excel (sheets)

| Sheet name                      | Contents                                               |
| ------------------------------- | ------------------------------------------------------ |
| `classMethods`                  | Class method signatures, access modifiers, line counts |
| `interfaceOperations`           | Interface method definitions                           |
| `classFields`                   | Field names, types, access modifiers                   |
| `classToClassRelations`         | Direct class-to-class dependency edges                 |
| `classToInterfaceRelations`     | Class-to-interface usage edges                         |
| `interfaceToClassRelations`     | Interface-to-class relations                           |
| `interfaceToInterfaceRelations` | Interface inheritance edges                            |
| `fieldClassRelations`           | Field-based class dependencies                         |
| `fieldInterfaceRelations`       | Field-based interface dependencies                     |
| `classNumberOfLines`            | Lines of code per class                                |
| `methodNumberOfLines`           | Lines of code per method                               |

### Input: project-level structure Excel (sheets)

| Sheet name          | Contents                                      |
| ------------------- | --------------------------------------------- |
| `standardRelations` | Direct REST / RPC calls between microservices |
| `feignRelations`    | OpenFeign client-based inter-service calls    |
| `kafkaRelations`    | Kafka producer/consumer coupling              |

### Output: `result/metrics_values/<project>.xlsx`

**Sheet: "Single Microservice"** – one row per microservice:

| Microservice | CA  | CE  | ADS | AIS | aMCI | eMCI | aMQM (α=0) | eMQM (α=0) | …   |
| ------------ | --- | --- | --- | --- | ---- | ---- | ---------- | ---------- | --- |
| pf-outside   | 0   | 3   | 3   | 0   | …    | …    | …          | …          | …   |
| pf-user      | 4   | 1   | 1   | 4   | …    | …    | …          | …          | …   |

**Sheet: "Pair Microservices"** – one row per directed microservice pair:

| From       | To      | MQM (α=0) | MCI  | …   |
| ---------- | ------- | --------- | ---- | --- |
| pf-outside | pf-user | 0.12      | 0.08 | …   |

### Output: `result/experiments/correlation/tables.xlsx`

Spearman correlation coefficients and p-values between all metric pairs, with one sheet per MQM α value (0, 0.2, 0.5, 0.7, 0.9, 1.0).

Corresponding bar charts are saved as `MQM.png`, `eMQM.png`, and `aMQM.png` in the same directory.

### Output: `result/experiments/pca/tables.xlsx`

Eigenvalues, explained variance percentages, and component loadings for the single-microservice and pair-microservice metric sets.

### Output: `result/experiments/discriminative_power/tables.xlsx`

Discriminative power ratios for:

- **Pair metrics**: MQM, MCI, CaT
- **Afferent metrics**: aMQM, aMCI, CA, AIS
- **Efferent metrics**: eMQM, eMCI, CE, ADS

---

## Metrics Reference

| Metric   | Full Name                   | Scope  | Description                                                                                                                                                 |
| -------- | --------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MQM**  | Microservice Quality Metric | Pair   | Depth-weighted coupling score using an α parameter (0–1) to control depth sensitivity. Combines integration depth (outgoing) and dispatch depth (incoming). |
| **MCI**  | Microservice Coupling Index | Pair   | Ratio of dependent entities to interfaces, weighted by class distances.                                                                                     |
| **CA**   | Afferent Coupling           | Single | Number of microservices that depend on (call) this microservice.                                                                                            |
| **CE**   | Efferent Coupling           | Single | Number of microservices this microservice depends on (calls).                                                                                               |
| **AIS**  | Afferent Instability Score  | Single | Count of distinct microservices with afferent (incoming) relations.                                                                                         |
| **ADS**  | Afferent Dependency Score   | Single | Count of distinct microservices with efferent (outgoing) relations.                                                                                         |
| **aMQM** | Afferent MQM                | Single | Aggregated MQM over all afferent (incoming) relations.                                                                                                      |
| **eMQM** | Efferent MQM                | Single | Aggregated MQM over all efferent (outgoing) relations.                                                                                                      |
| **aMCI** | Afferent MCI                | Single | Aggregated MCI over all afferent relations.                                                                                                                 |
| **eMCI** | Efferent MCI                | Single | Aggregated MCI over all efferent relations.                                                                                                                 |

The α parameter in MQM and aMQM/eMQM is evaluated at six values: **0, 0.2, 0.5, 0.7, 0.9, 1.0**.

---

## Replication Guide

Follow the steps below to fully replicate the experimental results reported in the paper.

### 1. Obtain the 15 benchmark projects

Clone or download the compiled bytecode for each of the 15 projects used in the study. Place each project's compiled microservices as sub-directories inside `data/<project-name>/`:

| Project name (data directory)                 | GitHub repository                                                                                                                   |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | --- |
| `spring-boot-microservices`                   | [anilallewar/microservices-basics-spring-boot](https://github.com/anilallewar/microservices-basics-spring-boot)                     |
| `E-Wallet-Service`                            | [sanjay035/E-Wallet-Service](https://github.com/sanjay035/E-Wallet-Service)                                                         |
| `ancba`                                       | [anjoy8/ancba](https://github.com/anjoy8/ancba)                                                                                     |
| `Ecommerce-website-Microservice-architecture` | [shivu2002a/Ecommerce-website-Microservice-architecture](https://github.com/shivu2002a/Ecommerce-website-Microservice-architecture) |
| `Andante`                                     | [kacper1134/Andante](https://github.com/kacper1134/Andante)                                                                         |
| `SuperBoot`                                   | [7040210/SuperBoot](https://github.com/7040210/SuperBoot)                                                                           |
| `microservice-recruit`                        | [stalary/microservice-recruit](https://github.com/stalary/microservice-recruit)                                                     |
| `light-reading-cloud`                         | [Zealon159/light-reading-cloud](https://github.com/Zealon159/light-reading-cloud)                                                   |
| `spring-cloud-shop`                           | [SiGuiyang/spring-cloud-shop](https://github.com/SiGuiyang/spring-cloud-shop)                                                       |
| `hanzo-cloud`                                 | [hanzoai/cloud](https://github.com/hanzoai/cloud)                                                                                   |
| `springcloud-course`                          | [yudiandemingzi/spring-cloud-study](https://github.com/yudiandemingzi/spring-cloud-study)                                           |
| `mall-swarm`                                  | [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm)                                                                   |
| `RuoYi-Cloud`                                 | [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud)                                                           |
| `mall-cloud-alibaba`                          | [mtcarpenter/mall-cloud-alibaba](https://github.com/mtcarpenter/mall-cloud-alibaba)                                                 |
| `dolphin`                                     | [siwiwit/dolphin-platform](https://github.com/siwiwit/dolphin-platform)                                                             |     |

For each project, compile all microservices using:

```bash
mvn clean package -DskipTests
```

then copy the resulting `.class` files into `data/<project-name>/<microservice-name>/`.

### 2. Populate common microservice lists

For each project, create `data_common/<project-name>_common.txt` listing microservices that are shared utility/library services (these are excluded from the coupling computation). Leave the file empty if none apply.

Example – `data_common/microservice-recruit_common.txt`:

```
pf-gateway
```

### 3. Run the Java Parser

```bash
cd Parser

# Edit Main.java: set the data path to the absolute path of your data/ directory
# Example (Linux/macOS):
#   ProjectManager.getProjectNames("/home/user/MicroserviceMeasure/data/")
# Example (Windows):
#   ProjectManager.getProjectNames("C:\\Users\\user\\MicroserviceMeasure\\data\\")

mvn clean package -DskipTests
mvn exec:java@run
cd ..
```

This step produces one `*_structure.xlsx` per microservice and one per project inside `data/<project>/`.

### 4. Run the Python Analysis

```bash
python code/main.py
```

Expected console output for each project:

```
Project: microservice-recruit
Number of microservices: 8
Number of classes: 312
Number of interfaces: 47
Number of methods: 1840
Number of fields: 683
...
```

### 5. Verify the results

After the analysis completes, inspect the following output files and compare them to the tables in the paper:

| Paper section              | Output file                                                   |
| -------------------------- | ------------------------------------------------------------- |
| Metric values (Table X)    | `result/metrics_values/<project>.xlsx`                        |
| RQ1 – Spearman correlation | `result/experiments/correlation/tables.xlsx` + `*.png` charts |
| RQ2 – PCA analysis         | `result/experiments/pca/tables.xlsx`                          |
| RQ3 – Discriminative power | `result/experiments/discriminative_power/tables.xlsx`         |

---

## Troubleshooting

**`FileNotFoundError` when running `code/main.py`**

Ensure all `*_structure.xlsx` files exist inside `data/<project>/` before running the Python script. These are generated by the Java Parser (Step 1).

**Java Parser produces empty Excel files**

- Verify the data path in `Main.java` is correct and uses the right path separator for your OS.
- Ensure the `.class` files are organized as `data/<project>/<microservice>/**/*.class`.
- Check that microservices contain compiled Spring Boot / Spring Cloud code (the parser looks for `@RestController`, `@FeignClient`, `@KafkaListener` annotations).
