# Biweekly Report

# Dhilan, [Last Name]

## Dropout_FashionMNIST_Keras.ipynb

In this file I apply dropout, from the lecture on "Dropout: A Simple Way to Prevent Neural Networks from Overfitting", to the Fashion-MNIST dataset from Kaggle using Keras. I train the same network with several dropout rates and compare how each one does on pictures it was not trained on. I find that without dropout the network overfits: its validation loss starts rising after about 5 epochs while its training loss keeps falling. A dropout rate of 0.3 stops that rise, and after 30 epochs its validation loss is about a third lower (0.315 against 0.461), though validation accuracy only moves from 0.892 to 0.897 and much of the gain could also come from stopping the plain network early. A rate of 0.8 is too much and causes underfitting. The network I kept reaches 88.9% accuracy on the test set, with most of its mistakes between shirts, T-shirts, pullovers and coats.

