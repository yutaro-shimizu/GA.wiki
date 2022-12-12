For the coevolutionary algorithms, not only the host algorithm but now the parasite dataset also evolves. The basic framework is the same, but the nuance at each step is slightly altered:
1. initialize population: when the population is initialized each individual is packed in a dictionary with the following attributes:
     1. MLP classifier:[ sklearn.neural_network.MLPClassifier](http://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html)
     2. train score: score for the MLP classifier updated by MLPClassifier.score()
     3. test score: uses the global test dataset to compute MLPClassifier.score()
     4. parasite_X_train: probabilistically selects 10 images per digit from the population of MNIST handwritten digits.
     5. parasite_y_train: the correct label for each digit for supervised learning.
2. fitness calculation
3. selection/migration: selection of the host algorithm is the same as the one described for the evolutionary algorithms. The selection of the parasite dataset is a new addition to this algorithm. Similar to the NNs, parasites also migrate based on the fitness score of the parasites. The whole set of parasites migrates (i.e. 10 * 10 = 100 digits) per iteration. For nonspatial (co-)evolution, the selection is probabilistic. A new parent is chosen based on the softmax probability per cell.
4. mutation: the mutation amount and rate are still being explored with the current hyps likely being too intense altering images too much and overfitting handwritten images.
5. Repeat 2-4