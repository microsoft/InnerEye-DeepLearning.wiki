# Essential parameters
- `train_batch_size`: How many image patches are fed through the model at one time during training?
- `crop_size`: How large are the image patches that are fed into the model?

# Present defaults
We built the Prostate segmentation models on [Azure ND24](https://docs.microsoft.com/en-us/azure/virtual-machines/nd-series) VMs. Those have 4
Tesla P40 GPUs with particularly large RAM, 24 GB per GPU. For these GPUs, we use
- `crop_size=(64, 224, 224)`
- `train_batch_size=8`

If you want to adjust the models to run on smaller GPUs, it is best to first tune the `train_batch_size` parameter. 
When running on [Azure NC24](https://docs.microsoft.com/en-us/azure/virtual-machines/nc-series) with 4 Tesla K80 GPUs with 12 GB per GPU,
try `train_batch_size=4`.
