# VAE Embeddings

I am now experimenting with a Variational Autoencoder (VAE) to generate the embeddings as a replacement for RWKV's own embeddings. This VAE model is capable of generating a embeddings matrix which is extracted and reconstructed from the compressed latent space, for a given input sequence. The train has gone great, with the loss smoothly converging to a good minimum:

![loss](https://github.com/webpolis/musai/assets/1072797/a1bd1078-3cad-490f-b11a-c55939961faa)

My assumption is that replacing the embeddings portion of the [RWKV model](https://github.com/BlinkDL/RWKV-LM/blob/main/RWKV-v4neo/src/model.py#L518) with this pre-trained version will help to generate more meaningful sequences, reflecting more reliably the "soul" of a given dataset. It also provides a way to direct the resulting sequences onto various directions, depending on the characteristics of the pre-trained embeddings.

The initial proposal for this model is available at [this notebook](https://github.com/webpolis/musai/blob/main/notebooks/vae.ipynb).