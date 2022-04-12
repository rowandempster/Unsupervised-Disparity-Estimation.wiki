# Mar 29

- Got IRS dataset (well the resturaunt one) onto the WATO cluster
- Doing loss function analysis

- Use a aux segmentation task

# April 5

- Implemented unsupervised loss via torch.index_put, need to look into how to batch the operations
- Confirmed that specular surfaces have large L1 and SSIM loss under g.t. depth
- How to evaluate that any other loss metric we come up with is better than L1?
- Ideas for other loss metrics: 
  - Do pixels belong to the same semantic class
  - Calculate feature maps for real and estimated images and take L1 distance on those feature maps instead 

# April 12

- How to combine pixel and perceptual losses? Take min sensitivity? Take combination?
  - Don't know yet, but combination seems non-optimal, ask Yuri about it :)
- Quality metric disagrees with visualization? Do we trust it? Maybe expand to quality profile over a range of disturbances? 
  - Can't think any of reason why not to trust it. Going to ask Yuri about how to assess the discriminative efficacy of loss functions.
  - Also try experimenting with different disturbance distributions; e.g. all the same amount positive
- Schedule office hours w/ Yuri on the 14th

