# Input Files
**1. High-resolution scHi-C contact maps**: Single cell Hi-C files in `.hic` form.

**2. A/B compartments profile**: The A/B compartment score of cells in the form of a dictionary, where key is the cell name and value is the corresponding A/B compartment score The file name needs to be `'scAB_compartment.npy'`.

**3. cell type profile**: Multiple .txt files store single cell cell type or tagged information. In a certain directory, there should be .txt files with different cell tags, where the single cell IDs under that cell tag are stored in the `.txt`.


# Training scHiEnhance
## Step1: Data processing
First, run the command to pre-process the data.

```
cd scHiEnhance
python Processor.py

'
required arguments:
-indir              root directory where high resolution intrachromosomal Hi-C interaction .hic profile are stored
-outdir             output directory to write preprocessing results to 

optional arguments:
-chr_list           chromosomes list to analyse(list)              Dedault: ['1','2','3','4','5','6','7','8','9','10','11','12','13','14','15','16','17','18','19']
-resolution         single cell Hi-C resolution(int)               Dedault: 10000
-chunk              chunk size to split scHi-C(int)                Dedault: 200
-padding            whether padding when dividing scHi-C(bool)     Dedault: True  
-masking_ratio      masking ratio to impute(float)                 Dedault: 0.6      
'
```
Output: 
* A `h5_hic_dataset.h5py` file includes all patches information.

The command will perform the following tasks:
* At a certain high `resolution`, scHi-C contact maps are divided into non-overlapping `chunk`-size patches in the range of 0-2 Mb.
* Given a certain `masking ratio`, masking matrics for each patch are generated.


## Step2: Train the patch-wise VAE
Second, training patch-wise Variational Autoencoder(VAE) to obtain patch-wise representations.
```
python Patch_wise_VAE.py

'
required arguments:
-dir                 root directory where high resolution intrachromosomal Hi-C patch-wise profile is stored
-AB_dir              root directory where scHi-C A/B compartment profile is stored

optional arguments:
-num_epochs           number of training epochs
-learning_rate        learning rate
-cuda                 whether to use cuda
-test_ratio           test dataset frequency
-batch_size           batch size
'
```

Output: 
* A `patch_wise_VAE.save` file storing patch-wise VAE model.
* A `patch_wise_features.hdf5` file including patch-wise representations and A/B compartment profile.

The command will perform the following tasks:
* Train patch-wise VAE through `h5_hic_dataset.h5py` containing patch information while masking a certain ratio of zero-value each patch.
* Generate patch-wise representations for each cell combined with A/B compartment profile for POE framework input.

## Step3: Train the POE framework
Third, training the Product-of-experts(POE) framework.
```
python POE_VAE.py

'
required arguments:
-dir                  root directory where patch-wise representations are stored

optional arguments:
-num_epochs           number of training epochs
-learning_rate        learning rate
-cuda                 whether to use cuda
-test_ratio           test dataset frequency
-batch_size           batch size      
'
```

Output: 
* A `poe_z.hdf5` file including cell-wise representations.
* A `poe_impu_rx.hdf5` file including reconstructed patch-wise representations from POE framework.
* A `POE_VAE.save` file storing POE model.

The command will perform the following tasks:
* Train POE framework through `patch_wise_features.hdf5`.
* Generate cell-wise representations for clustering.
* Generate recstructed patch-wise representations for reconstructing completed patches each chromosome and each cell.

## Step4: Reconstructing imputed high-resolution scHi-C contact maps.
Fourth, reconstructing the imputed high resolution scHi-C contact maps combined with A/B compartment information.
```
python Reconstruction.py

'
required arguments:
-dir                  root directory where recstructed patch-wise representations are stored

optional arguments:
-cuda                 whether to use cuda
-num_workers          number of workers    
'
```

Output: 
* A `impu_rec.hdf5` file storing imputed high-resolution scHi-C contact maps.

The command will perform the following tasks:
* Feed `poe_impu_rx.hdf5` into patch-wise decoder and then generate imputed high-resolution scHi-C contact maps.

## Step5(Optional): 
### 1. Clsutering
```
python Visualization.py
'
required arguments:
-dir                  root directory where cell-wise combined representations from POE framework are stored
-cell_type            file path containing cell type information

optional arguments:
-cuda                 whether to use cuda
-num_workers          number of workers    
'
```
Output: 
* A figure including the UMAP result and ARI score.

### 2. Generation
```
python POE_generation.py
'
required arguments:
-dir                  root directory where conatains patch-wise representations
-gen_epoch            epoch number of generation
-gen_num              the multiple of generative cells over raw cells

optional arguments:
-cuda                 whether to use cuda
-batch_size           batch size  
'
```
Output: 
* A `generation_rx_${gen_num}_${gen_epoch}.hdf5` file.