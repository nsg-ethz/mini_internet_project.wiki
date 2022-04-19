# Autoconfiguration

During the project, it may happen that you need to configure an AS that was not preconfigured by default.
For instance, its usually good to make few more ASes than what is actually needed, e.g., in case more students join the project after it starts. 
However, in case they are not used, you will need to configure these ASes to enable network-wide connectivity.
We thus provide a script that autoconfigures the layer 3 part of a given AS. 

The script is available in the `utils/autoconfiguration/configure_as.sh` directory.
Before running it, you simply need to update the `PLATFORM_DIR` variable and also write each AS you want to autoconfigure.