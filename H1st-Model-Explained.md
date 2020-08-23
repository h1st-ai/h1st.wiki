The H1st `Model` concept is central to the way H1st works. `Model` presents a uniform interface to its users, whether the underlying model is boolean logic, fuzzy logic, a Scikit-learn random forest, or a Tensorflow neural network. This makes it possible for you to use and combine `Models` in `Graphs` or `Ensembles` easily. Every H1st `Model` has the same set of functions:
```
import h1st as h1

m = h1.Models.RandomForest()

data = m.get_data()
m.explore_data(data)

prepared_data = m.prep_data(data)

m.train(prepared_data)
m.evaluate(prepared_data)

input_data = ...
m.predict(input_data)
```