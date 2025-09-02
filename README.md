DEG_Classification_Assignment-
Assignment for DEG classification using R

DEG Classification Pipeline
📌 Overview

This repository contains an R script for classifying differentially expressed genes (DEGs) into three categories:
Upregulated
Downregulated
Not Significant

The classification is based on user-defined thresholds for log2FoldChange and adjusted p-values (padj).

📂 Repository Structure
classify_genes.R → R script with the classification pipeline.
DEGs_Data_1.csv → Input dataset 1 (provided).
DEGs_Data_2.csv → Input dataset 2 (provided).
Processed_DEGs_Data_1.csv → Output dataset 1 with classification results.
Processed_DEGs_Data_2.csv → Output dataset 2 with classification results.

⚙️ Methodology
Load input CSV files.
Apply thresholds:
padj < 0.05
log2FoldChange >= 1 → Upregulated
log2FoldChange <= -1 → Downregulated
Otherwise → Not Significant
Save processed files with classifications.
source("classify_genes.R")

# Run classification
process_data("DEGs_Data_1.csv", "Processed_DEGs_Data_1.csv")
process_data("DEGs_Data_2.csv", "Processed_DEGs_Data_2.csv")
