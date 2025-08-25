# singularity-cosmos1-diffusion-renderer
singularity setup script for [cosmos1-diffusion-renderer](https://github.com/nv-tlabs/cosmos1-diffusion-renderer)

For commit: [ec7caf6](https://github.com/nv-tlabs/cosmos1-diffusion-renderer/tree/ec7caf63f5058366d1c72bbd3f2f1a79438246f1) (August 7, 2025)

I found that A100 GPU will be freeze when running Cosmos1-Diffusion-Renderer. The work around is to replace TransformerEngine's attention with Pytorch's attention, which can be done by manually replace this line

https://github.com/nv-tlabs/cosmos1-diffusion-renderer/blob/ec7caf63f5058366d1c72bbd3f2f1a79438246f1/cosmos_predict1/diffusion/module/attention.py#L204

to 

```
self.backend = "torch"
```

## Getting started 

```
git clone https://github.com/pureexe/singularity-cosmos1-diffusion-renderer.git
cd singularity-cosmos1-diffusion-renderer
singularity build --fakeroot cosmos1-diffusion-renderer.sif singularity.def
```