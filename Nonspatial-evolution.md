This is the most naive algorithm that is based on the traditional design of Genetic Algorithms. Distributed on a grid of two-dimensional M x M sites with wrap-around boundaries. The search is well-mixed across the whole population with only the host algorithm evolving. Here are some features per step of the algorithm:
Initialize population:
the following hyperparameters determine the initial conditions of the population:
generation: this determines the duration of the training, generally the longer the generation the better the accuracy until convergence
population: this determines the number of agents that go through the search. Generally, the more the better the accuracy. Both generation and population use up more computational resources. 
hidden nodes: currently the default is 1 hidden layer with 10 hidden units for simplicity. This is a multi-layered perception Neural Network classifier, not a deep neural network. These three hyperparameters are concerned with the initialization of the population.
mutation amount: the default is 0.5; evolving neural networks relatively frequently allows broad and robust exploration of genes the neural networks can take.
mutation rate: this is set to 0.001 based on hyperparameter turning. This further needs to be backed by a literature review on the plausible range of weights the algorithm can take.
Fitness calculation: I use sklearn.neural_network package to calculate the accuracy for training, validation, and test scores. Currently, I’m convoluting the use of validation and test accuracy at each step of the algorithm so this has to be reorganized.
Selection/migration: this step is the evolutionary driver that encourages the progression (Darwin, 1859) of agents. Modern biology identifies four evolutionary drivers (mutation, migration, genetic drift, and recombination), but the design of this algorithm only includes selection and migration. Currently, the top 20% of parents are chosen and randomly fill the new set of the population with replacements.
Mutation: the rate and amount from hyperparameter input determine the intensity of mutation. Currently, the weights of neural networks are vectorized into a single array as genome and random sites increment/decrement by a small amount. The change in the weights in this step drives evolution.
Repeat 2-5
