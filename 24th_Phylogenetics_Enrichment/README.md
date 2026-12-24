# Day 9: Phylogenetics and Enrichment Analysis

Thursday, 24 December 2026

## Link for getENRICH (CLI): https://github.com/BioinformaticsOnLine/getENRICH
## Link for getENRICH (GUI): https://getenrich.igib.res.in/

# Set conda env:
```bash
conda env create -f install_getENRICH_dependence.yml
conda activate getenrich
conda env update -f install_getENRICH_dependence.yml --prune
```

# Processing eggNOG-mapper Annotation Files

This workflow extracts and filters the required information from an eggNOG-mapper annotation file (`emapper.annotations.txt`).

## Steps

### 1. Remove comment/header lines

Remove all lines starting with `##` from the original annotation file.

```bash
sed '/^##/d' emapper.annotations.txt > file1.txt
```

### 2. Extract specific columns

Extract the first column and the 12th column (KEGG_ko) using tab as the field delimiter.

```bash
awk -F"\t" '{print $1"\t"$12}' file1.txt > file2.txt
```

### 3. Remove lines containing hyphens

Remove all lines containing `-` from the extracted data.

```bash
grep -v "-" file2.txt > file3.txt
```

### 4. Extract the first comma-separated value

Extract the first field using comma (`,`) as the delimiter.

```bash
awk -F"," '{print $1}' file3.txt > file4.txt
```

## Output Files

| File | Description |
|---|---|
| `file1.txt` | Annotation file without comment lines |
| `file2.txt` | Extracted first and 12th columns |
| `file3.txt` | Data after removing lines containing hyphens |
| `file4.txt` | Final extracted first comma-separated field |

## Complete Workflow

Run all commands sequentially:

```bash
sed '/^##/d' emapper.annotations.txt > file1.txt

awk -F"\t" '{print $1"\t"$12}' file1.txt > file2.txt

grep -v "-" file2.txt > file3.txt

awk -F"," '{print $1}' file3.txt > file4.txt
```

**Final output:** `file4.txt`


