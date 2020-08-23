Most data science today is modeled as monolithic problems. You are typically bounded by the dataset you have, with one target decision for your model to make. Outside of that role, it's the problem of the data engineers, the operators, or the business. This is a very restrictive view of data science.

The real world is more complex, and more rewarding. Any project of any decent complexity is really a workflow, a flowchart, or a graph of data-processing and decision-making activities. H1st `Graphs` allows you to model this real world very easily, and your scope of work or influence can extend well throughout the business workflow, not just the one predictive model. You build a `Graph` as follows:
```
from h1.core.graph import Graph

g = Graph()
g.start()
 .add(Model1())
 .add(model2())
 .add(Decision(Model3())
 .add(yes=Model4(), no=Model5())
 .end()
```

Another significant use of `Graph` is to allow you to break a single, difficult-to-optimize 