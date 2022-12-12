Combining the methods of spatial and coevolutionary learning, this model mimics biological coevolution in each step as follows:
1. Initialize population: each cell in the grid contains one set of neural networks and 100 - 1000 MNIST handwritten images. 
2. Fitness calculation: fitness for the host Neural Networks is computed by their ability to correctly classify images (defend against MNIST trying to throw off the algorithm) and fitness is computed for MNIST images by how well they were misclassified (intruding Neural Network’s performance).
3. selection/migration: the scope of selection and migration is limited to nearby grids as described previously. Both host and parasite are selected and migrate independently depending on each of their fitness scores. 
4. Mutation: in this step, MNIST images also mutate based on pre-selected mutation rate and amount. The default is to mutate half of the pixel values per digit and increment/decrement a value from a normal distribution (mean=1).
5. Repeat 2-5
