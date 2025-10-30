## Data-Version-Control

### 1. Initialize DVC

```bash
# Initialize DVC in your Git repository
dvc init

# Commit the initialization files
git add .dvc .gitignore
git commit -m "Initialize DVC"
```

---

### 2. Track Your Data

```bash
# Add your dataset to DVC tracking
dvc add data/raw/data.csv

# Commit the generated .dvc file
git add data/raw/data.csv.dvc .gitignore
git commit -m "Track dataset with DVC"
```

---

### 3. Set Up Remote Storage

```bash
# Example: Add a remote storage (Amazon S3, Google Drive, etc.)
dvc remote add -d myremote s3://mybucket/dvcstore

# (Optional) Add credentials for private buckets
dvc remote modify myremote access_key_id <YOUR_ACCESS_KEY>
dvc remote modify myremote secret_access_key <YOUR_SECRET_KEY>

# Push data to remote
dvc push
```

>  DVC stores large files in the remote storage and only keeps small `.dvc` metafiles in Git.

---

### 4. Retrieve Data

```bash
# Pull data files from remote storage
dvc pull
```

---

### 5. Create and Run a Pipeline

```bash
# Example: Add a data preprocessing stage
dvc stage add -n preprocess \
    -d src/preprocess.py -d data/raw/data.csv \
    -o data/processed/data_clean.csv \
    python src/preprocess.py data/raw/data.csv data/processed/data_clean.csv

# View the pipeline DAG
dvc dag

# Reproduce the pipeline (runs only changed stages)
dvc repro
```

---

### 6. Check Status & Metrics

```bash
# Show pipeline status and changes
dvc status

# Display tracked metrics
dvc metrics show
```

---

### 7. Maintenance & Cleanup

```bash
# List tracked files
dvc list .

# Remove a DVC-tracked file
dvc remove data/raw/data.csv.dvc

# Show project info
dvc info
```

---

### Example End-to-End Workflow

```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# Get latest data from DVC remote
dvc pull

# Reproduce the pipeline (if needed)
dvc repro

# Run training
python train.py

# Push new model/data to remote
dvc push
```

