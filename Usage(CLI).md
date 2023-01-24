# Input Files
1. **High-resolution scHi-C contact maps**: Single cell Hi-C files in .hic form.

2. **A/B compartments profile**: The A/B compartment score of cells in the form of a dictionary, where key is the cell name and value is the corresponding A/B compartment score The file name needs to be 'scAB_compartment.npy'.

3. **cell type profile**: Multiple .txt files store single cell cell type or tagged information. In a certain directory, there should be .txt files with different cell tags, where the single cell IDs under that cell tag are stored in the .txt.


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
* A .h5py file includes all patches information.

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
* patch -wise VAE model.

The command will perform the following tasks:
* Train patch-wise VAE through .h5py containing patch information while masking a cetain ratio of zero-value each patch.
* Generate patch-wise representations for POE framework input.

## Step3: Train the POE framework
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



