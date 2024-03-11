Philip Isola, 2024 (https://youtu.be/UEJqxSVtfY0?feature=shared)

# Summary 1

* Deep nets are compositions of simple functions.
* They are trained with gradient descent.
* The most important parameter you must tune is learning rate.

# Summary 2

* The two main layer types in deep nets are linear layer and point-wise nonlinearity. 
* The common motif of almost all deep nets is:
linear -> nonlinearity -> linear -> nonlinearity -> ...

Question: what class of functions can we express with deep nets? Answer: Everything (that's continuous)

Approximating a univariate function with an MLP
1. Approximate univariate continuous functions by indicator functions.
2. Use ReLU to build continuous approximation to indicator functions. (takes two layers)
3. Combine linearly such approx indicator functions using layer 3.
 



