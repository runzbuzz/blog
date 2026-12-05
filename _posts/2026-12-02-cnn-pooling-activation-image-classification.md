---
layout: post
title: "Pooling and Activation Functions Comparison in Soft LeNet-5 for Image Classification"
categories: [AI, Deep Learning]
category: AI Experiments
description: "What is the best combination of pooling and activation functions for image classification of handwritten digits and numbers? We answer this by testing average vs. max pooling with many activation functions and comparing the performance of each combination. We use LeNet-5 as the base convolutional neural network and modify it. We used the Adam optimizer and SoftMax for the last layer, hence the name Soft LeNet-5."
author: aalobaid
length: 7
cover: cnn-pooling-activation-lenet-5/cnn-pooling-activation-image-classification-cover.png
toc: true
---

<!--
title: "Pooling and Activation Functions Comparison for Image Classification in Convolutional Neural Networks"

-->

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>


.bar-canvas{
    max-height: 17rem;
}

/*
canvas{
  height: 30rem;	
}


.chart-container {
    position: relative;
    width: 100%;
    height: 30rem;
}


@media (max-width: 768px) {
    .chart-container {
        height: 1550px;
    }
}
*/

.chart-controls.button {
    color: white;
    background-color: #64748b;
    margin: 4px;
    padding: 8px 14px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}



.footnotes a.reversefootnote {
  font-size: 0; /* Hides the default ↩ character */
  text-decoration: none;
}


.footnotes a.reversefootnote::after {
  content: "↑"; /* Or use a symbol like "⤴" or "▲" */
  font-size: 0.8rem;
  color: #0066cc;
}


</style>

<script src="https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js" defer></script>




Soft LeNet-5 is what we called the CNN architecture we used in this work, which is based on the [original LeNet architecture idea by LeCun et al. (1988)](https://doi.org/10.1109/5.726791)  using simplification of [Andrew Ng](https://www.andrewng.org/) that he presented in his [CNN course](https://www.coursera.org/learn/convolutional-neural-networks/), [adam optimization](https://doi.org/10.48550/arXiv.1412.6980), and softmax for the last layer, hence the prefix "Soft".



Here are two main questions that we would like to answer in this work: 
1. Which yields better performance? average pooling or maximum pooling on Soft LeNet-5? 
2. Which activation function achieves the best performance on Soft LeNet-5?



## Soft LeNet-5 Architecture

Building on top of LeNet-5[^2], we used the same naming for the layers, C for convolution layers, F for fully connected layers, and S for subsampling, but we used the term pooling in the graph as well. We used a similar style when drawing the CNN.  



![Soft LeNet-5 Architecture]({{"/assets/forposts/cnn-pooling-activation-lenet-5/Soft LeNet-5.svg" | relative_url }})


<p id="soft-lenet-5-architecture" style="font-style:italic; color:#666; text-align:center; margin-bottom:6px;">
Soft LeNet-5 Architecture
</p>








## Pooling Methods

The term *pooling*, which is sometimes also called downsampling or subsampling,  is used to extract features and reduce the size of the input matrix. Average pooling and maximum pooling are among the most common pooling techniques used in Convolutional Neural Networks. 
 


### Average Pooling

Average pooling was used by the famous [LeNet-5 CNN](https://doi.org/10.1109/5.726791). The filter performs pairwise multiplication (the first element of the filter is multiplied by the first element in the input window), and then the average of the numbers in the resultant matrix is computed as the output.  This is repeated for each window, resulting in a smaller matrix.



### Max Pooling

It gained more attention later as it seemed to outperform average pooling (see [Scherer et al. (2010)](https://doi.org/10.1007/978-3-642-15825-4_10)). Similar to average pooling, pairwise multiplication is performed between the window of the input matrix and the filter, and the maximum value in the matrix is selected as the output (see [Ranzato et al. (2007)](https://doi.org/10.1109/CVPR.2007.383157)). This is repeated for each window.




## Activation Functions

Hidden layers use activation functions to learn non-linear complex patterns. 

The most famous activation function was sigmoid, then Tanh, and later ReLU, which was widely adopted by the community. Several activation functions were introduced after that. 

Here we briefly talk about each of these activation functions:

- Logistic
- Tanh
- ReLU
- Leaky ReLU
- ELU
- GELU
- Swish



### Sigmoid

Two of the most common sigmoid functions are the logistic sigmoid and Tanh.  The logistic function was historically the go-to activation function[^10] for networks. 

$$ f(x) = \frac{1}{1+e^{-x}}$$

Later, it was replaced by hyperbolic tangent, Tanh, which achieved faster convergence and superior accuracy [^7][^8]. 

$$f(x) = \frac{e^{x} - e^{-x}}{e^{x} + e^{-x}}$$


### ReLU

When ReLU came[^3][^7], it was the hot thing after Tanh, for the significant improvement, despite being used way before that[^4]. Today, many consider it the go-to activation function in CNN hidden layers[^11], despite advances that offer more accurate activation functions (e.g., ELU, GELU, and Leaky ReLU). ReLU, which stands for Rectified Linear Unit, addresses the vanishing gradient problem in Tanh when higher layers are saturated[^5]. This can cause slower convergence and may lead to a local minimum [^5]. 

$$ f(x) = \begin{cases} 
x & \text{if } x > 0 \\ 
0 & \text{if } x \le 0 
\end{cases}
$$

### Leaky ReLU

It was an update on ReLU published in 2013 by [Mass et al.](https://www.awnihannun.com/papers/relu_hybrid_icml2013_final.pdf) to address the problem of dead neurons in exchange for giving up the hard-zero sparsity in ReLU[^5], which can help the training if the gradient still propagates along some paths[^7].

$$f(x) = \begin{cases} 
x & \text{if } x > 0 \\ 
\alpha x & \text{if } x \le 0 
\end{cases}$$

### ELU

Exponential Linear Unit (ELU) was introduced by
[Clevert et al. in 2015](https://doi.org/10.48550/arXiv.1511.07289) to speed up learning in deep neural networks[^6][^1] as it pushes the mean of the activations to zero. It was reported to outperform ReLU and Leaky ReLU, and yielded higher accuracy[^6]. 

$$f(x) = \begin{cases} x & \text{if } x > 0 \\ \alpha (e^x - 1) & \text{if } x \le 0 \end{cases}$$


### GELU

It stands for Gaussian Error Linear Unit, which was proposed by [Hendrycks & Gimpel (2016)](https://doi.org/10.48550/arXiv.1606.08415). The idea is to use the CDF (Cumulative Distribution Function) of the normal distribution $$\mathcal{N}(0, 1)$$, which we denote as $$\Phi(x)$$. They also advised using an optimizer with momentum. We used the [Adam optimizer](https://doi.org/10.48550/arXiv.1412.6980), which satisfies this. Hendrycks & Gimpel in 2016 reported that GELU outperformed ReLU and ELU in several AI tasks[^1]


$$f(x) = x \, \Phi(x)$$



### Swish


Swish is intended to replace ReLU, especially on deep networks[^11]. It is sometimes called Swish-1[^11] or SiLU[^12] when $$\beta = 1$$. Swish achieved performance similar to or better than ReLU (see [Ramachandran et al. 2017](https://proceedings.neurips.cc/paper_files/paper/2017/file/5d44ee6f2c3f71b73125876103c8f6c4-Paper.pdf)). Other experiments show that GELU outperformed SiLU, and that SiLU outperformed both ELU and ReLU[^1].

$$f(x) = x \, \sigma(\beta x) = \frac{x}{1 + e^{-x}}$$





## Experiment Setup

We compare different pooling and activation functions on Soft LeNet-5.  We used the [TensorFlow](https://www.tensorflow.org/) with [Adam](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Adam) optimization and [Categorical Cross Entropy](https://www.tensorflow.org/api_docs/python/tf/keras/losses/sparse_categorical_crossentropy?version=stable) for the loss.  The source code of the [Soft LeNet-5 Experiment](https://github.com/runzbuzz/labs/tree/main/cnn-pooling-vs-activation) is publicly available on GitHub: [https://github.com/runzbuzz/labs/tree/main/cnn-pooling-vs-activation](https://github.com/runzbuzz/labs/tree/main/cnn-pooling-vs-activation).



## Datasets
We used the following datasets directly from [TensorFlow Datasets](https://www.tensorflow.org/datasets):
- [MNIST](https://www.tensorflow.org/datasets/catalog/mnist): The is the famous dataset about hand written digits, the modified NIST.
- [KMNIST](https://www.tensorflow.org/datasets/catalog/kmnist):  The Kuzushiji-MNIST is a Japanese dataset from [Kuzushiji](https://codh.rois.ac.jp/char-shape/). 
- [Fashion MNIST](https://www.tensorflow.org/datasets/catalog/fashion_mnist): This dataset include images from Zalando's clothes.
- [EMNIST](https://www.tensorflow.org/datasets/catalog/emnist): EMNIST is short for Extended MNIST, which includes hand written letters and digits[^13].



## Results and Discussion

### Testing Performance 

#### Pooling
For the logistic sigmoid, max pooling outperformed average pooling across all datasets, and the difference was significant (which also agrees with Hendrycks & Gimpel[^1]).

For the remaining activation functions, max pooling slightly outperformed average pooling across all datasets. 
The exception is GELU on MNIST, where average pooling outperformed max pooling.



#### Activation Functions
The logistic sigmoid consistently scored the lowest across all datasets, followed by Tanh. An exception occurs on the fashionMNIST dataset, where Tanh achieved the highest accuracy with max pooling.  

ReLU and Leaky ReLU outperformed sigmoid functions (Tanh and Logistic) on most datasets, as also observed by Maas et al. (2013)[^5]. 


We report the best-performing activation function on each dataset below:


| Dataset      | Average Pooling | Maximum Pooling |
| ------------ | --------------- | --------------- |
| MNIST        | GELU            | ReLU            |
| FashionMNIST | Leaky ReLU      | Tanh            |
| KMNIST       | GELU            | Swish           |
| EMNIST       | Swish           | Swish           |



### Validation Performance and Convergence

We observed no significant differences, except that the logistic sigmoid was by far the slowest to converge and had the lowest performance[^8]. 










## Limitation
This experiment compares different pooling and activation functions for the hidden layers on Soft LeNet-5. Therefore, these findings may not translate to other CNN architectures or applications, especially since LeNet-5 isn't very deep and some activation functions shine in deeper models [^6]. We also used the [Adam optimizer](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Adam), so different results might be obtained with other optimizers. For the experiments, we used three seeds, so we ran 3 runs for each pair of settings (pooling and activation function). Adding more runs would provide more reliable results and would likely increase the range gap of the different test results.



## Conclusion


We found that max pooling is superior to average pooling in most of the cases we tested. For the activation function, the logistic sigmoid resulted in the lowest performance and slowest convergence. Besides that, there isn't a significant difference in performance among the different activation functions. Even though Swish had the most wins (scoring highest in 3 out of the 8 settings), another function was often pretty close.  This isn't surprising, as many activation functions were developed to address issues in deeper convolutional neural networks. It would also be interesting to compare different CNN architectures to see whether a set of activation functions outperforms others, and whether the choice of pooling technique makes a difference in larger CNNs. 





<!-- MNIST -->

<div class="chart-container">
    <div class="chart-controls" id="mnistValaccuracyControls"></div>
    <canvas id="mnistValaccuracyChart"></canvas>
</div>


<div class="chart-container">
    <div class="chart-controls" id="mnistVallossControls"></div>
    <canvas id="mnistVallossChart"></canvas>
</div>

<div class="chart-container " >
    <canvas id="mnistTestChart" class="bar-canvas" height="300px"></canvas>
</div>


<!-- Fashion-MNIST -->


<div class="chart-container">
    <div class="chart-controls" id="fashionMnistValaccuracyControls"></div>
    <canvas id="fashionMnistValaccuracyChart"></canvas>
</div>

<div class="chart-container">
    <div class="chart-controls" id="fashionMnistVallossControls"></div>
    <canvas id="fashionMnistVallossChart"></canvas>
</div>


<div class="chart-container">
    <canvas id="fashionMnistTestChart" class="bar-canvas" height="300px"></canvas>
</div>


<!-- K-MNIST -->
<div class="chart-container">
    <div class="chart-controls" id="kMnistValaccuracyControls"></div>
    <canvas id="kMnistValaccuracyChart"></canvas>
</div>

<div class="chart-container">
    <div class="chart-controls" id="kMnistVallossControls"></div>
    <canvas id="kMnistVallossChart"></canvas>
</div>


<div class="chart-container">
    <canvas id="kMnistTestChart" class="bar-canvas" height="300px"></canvas>
</div>



<!-- E-MNIST -->
<div class="chart-container">
    <div class="chart-controls" id="eMnistValaccuracyControls"></div>
    <canvas id="eMnistValaccuracyChart"></canvas>
</div>

<div class="chart-container">
    <div class="chart-controls" id="eMnistVallossControls"></div>
    <canvas id="eMnistVallossChart"></canvas>
</div>


<div class="chart-container">
    <canvas id="eMnistTestChart" class="bar-canvas" height="300px"></canvas>
</div>







## References

[^1]: Hendrycks, Dan, and Kevin Gimpel. "Gaussian error linear units (gelus)." _arXiv preprint arXiv:1606.08415_ (2016).

[^2]: LeCun, Yann, et al. "Gradient-based learning applied to document recognition." _Proceedings of the IEEE_ 86.11 (1998): 2278-2324.

[^3]: Nair, Vinod, and Geoffrey E. Hinton. "Rectified linear units improve restricted boltzmann machines." _Proceedings of the 27th international conference on machine learning (ICML-10)_. 2010.

[^4]: Fukushima, Kunihiko. "Visual feature extraction by a multilayered network of analog threshold elements." _IEEE Transactions on Systems Science and Cybernetics_ 5.4 (1969): 322-333.

[^5]: Maas, Andrew L., Awni Y. Hannun, and Andrew Y. Ng. "Rectifier nonlinearities improve neural network acoustic models." _Proc. icml_. Vol. 30. No. 1. 2013.

[^6]: Clevert, Djork-Arné, Thomas Unterthiner, and Sepp Hochreiter. "Fast and accurate deep network learning by exponential linear units (elus)." _arXiv preprint arXiv:1511.07289_ (2015).

[^7]: Glorot, Xavier, Antoine Bordes, and Yoshua Bengio. "Deep sparse rectifier neural networks." _Proceedings of the fourteenth international conference on artificial intelligence and statistics_. JMLR Workshop and Conference Proceedings, 2011.

[^8]: LeCun, Yann, et al. "Efficient backprop." _Neural networks: Tricks of the trade_. Berlin, Heidelberg: Springer Berlin Heidelberg, 2002. 9-50.

[^9]: Kingma, Diederik P., and Jimmy Ba. "Adam: A method for stochastic optimization." _arXiv preprint arXiv:1412.6980_ (2014).

[^10]: Rumelhart, David E., Geoffrey E. Hinton, and Ronald J. Williams. "Learning representations by back-propagating errors." _nature_ 323.6088 (1986): 533-536.

[^11]: Ramachandran, Prajit, Barret Zoph, and Quoc V. Le. "Searching for activation functions." _arXiv preprint arXiv:1710.05941_ (2017).
[^12]: Elfwing, Stefan, Eiji Uchibe, and Kenji Doya. "Sigmoid-weighted linear units for neural network function approximation in reinforcement learning." _Neural networks_ 107 (2018): 3-11.

[^13]: Cohen, Gregory, et al. "EMNIST: Extending MNIST to handwritten letters." _2017 international joint conference on neural networks (IJCNN)_. IEEE, 2017.





<script>

// plugin to show the max and min
const errorBars = {
    id: "errorBars",

    afterDatasetsDraw(chart) {
        const { ctx, scales } = chart;

        ctx.save();
        ctx.strokeStyle = "#333";
        ctx.lineWidth = 1.5;

        chart.data.datasets.forEach((d, i) => {

            if (!d.min || !d.max || !chart.isDatasetVisible(i))
                return;

            const meta = chart.getDatasetMeta(i);

            meta.data.forEach((bar, j) => {

                if (d.min[j] == null || d.max[j] == null)
                    return;

                const x = bar.x;
                const yMin = scales.y.getPixelForValue(d.min[j]);
                const yMax = scales.y.getPixelForValue(d.max[j]);
                const width = 5;

                ctx.beginPath();

                // Vertical line
                ctx.moveTo(x, yMin);
                ctx.lineTo(x, yMax);

                // Lower horizontal cap
                ctx.moveTo(x - width, yMin);
                ctx.lineTo(x + width, yMin);

                // Upper horizontal cap
                ctx.moveTo(x - width, yMax);
                ctx.lineTo(x + width, yMax);

                ctx.stroke();
            });
        });

        ctx.restore();
    }
};



const mnistValAccuracyResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.9625555674235026,
                0.976277768611908,
                0.981166660785675,
                0.9831666747728983,
                0.9851666688919067,
                0.9862222472826639,
                0.9869999885559082,
                0.9865555763244629,
                0.9864444533983866,
                0.9856666723887125
            ],
            "min": [
                0.9603333473205566,
                0.9743333458900452,
                0.9788333177566528,
                0.981333315372467,
                0.9826666712760925,
                0.9848333597183228,
                0.9853333234786987,
                0.9856666922569275,
                0.9850000143051147,
                0.9848333597183228
            ],
            "max": [
                0.9660000205039978,
                0.9788333177566528,
                0.9836666584014893,
                0.9856666922569275,
                0.9879999756813049,
                0.987333357334137,
                0.9879999756813049,
                0.9881666898727417,
                0.9878333210945129,
                0.9866666793823242
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.9477777679761251,
                0.9662777781486511,
                0.9731666644414266,
                0.9769444266955057,
                0.9791666467984518,
                0.9806111057599386,
                0.9824444452921549,
                0.983222226301829,
                0.984333336353302,
                0.9852777719497681
            ],
            "min": [
                0.9448333382606506,
                0.9639999866485596,
                0.9723333120346069,
                0.9763333201408386,
                0.9781666398048401,
                0.9786666631698608,
                0.9808333516120911,
                0.9819999933242798,
                0.9831666946411133,
                0.9848333597183228
            ],
            "max": [
                0.949999988079071,
                0.968500018119812,
                0.9738333225250244,
                0.9781666398048401,
                0.9803333282470703,
                0.9818333387374878,
                0.9836666584014893,
                0.984499990940094,
                0.9853333234786987,
                0.9854999780654907
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.9682777722676595,
                0.9796666701634725,
                0.9826666712760925,
                0.9836666782697042,
                0.9851666688919067,
                0.9853333433469137,
                0.9853333433469137,
                0.9851110974947611,
                0.9860000014305115,
                0.9860555529594421
            ],
            "min": [
                0.9666666388511658,
                0.9785000085830688,
                0.9804999828338623,
                0.9823333621025085,
                0.984000027179718,
                0.984000027179718,
                0.9850000143051147,
                0.984499990940094,
                0.9851666688919067,
                0.9858333468437195
            ],
            "max": [
                0.9693333506584167,
                0.9808333516120911,
                0.984000027179718,
                0.9848333597183228,
                0.9863333106040955,
                0.9863333106040955,
                0.9858333468437195,
                0.9854999780654907,
                0.9865000247955322,
                0.9863333106040955
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.9512222210566202,
                0.9698888858159384,
                0.9750555356343588,
                0.9787222345670065,
                0.9810555577278137,
                0.9823888937632242,
                0.9837222099304199,
                0.9844444592793783,
                0.9842777649561564,
                0.984500010808309
            ],
            "min": [
                0.9483333230018616,
                0.9683333039283752,
                0.9731666445732117,
                0.9776666760444641,
                0.9800000190734863,
                0.9803333282470703,
                0.9819999933242798,
                0.9826666712760925,
                0.9836666584014893,
                0.984333336353302
            ],
            "max": [
                0.9568333625793457,
                0.9725000262260437,
                0.9764999747276306,
                0.9793333411216736,
                0.9821666479110718,
                0.984333336353302,
                0.9853333234786987,
                0.9856666922569275,
                0.984666645526886,
                0.9848333597183228
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.9693333506584167,
                0.9769444465637207,
                0.9835555553436279,
                0.9852222204208374,
                0.9861111044883728,
                0.985277791817983,
                0.9855555693308512,
                0.9868888854980469,
                0.9866111079851786,
                0.9861111044883728
            ],
            "min": [
                0.9679999947547913,
                0.9760000109672546,
                0.9825000166893005,
                0.98416668176651,
                0.9853333234786987,
                0.9835000038146973,
                0.9818333387374878,
                0.9858333468437195,
                0.9858333468437195,
                0.984499990940094
            ],
            "max": [
                0.9700000286102295,
                0.9785000085830688,
                0.984499990940094,
                0.9863333106040955,
                0.9871666431427002,
                0.9865000247955322,
                0.9883333444595337,
                0.987666666507721,
                0.987666666507721,
                0.9871666431427002
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.9566666682561239,
                0.9705555637677511,
                0.9764999945958456,
                0.9802777965863546,
                0.9830000003178915,
                0.9838888843854269,
                0.9844444394111633,
                0.984333336353302,
                0.984000007311503,
                0.9851111173629761
            ],
            "min": [
                0.9545000195503235,
                0.9701666831970215,
                0.9738333225250244,
                0.9778333306312561,
                0.9816666841506958,
                0.9829999804496765,
                0.9838333129882812,
                0.9835000038146973,
                0.9831666946411133,
                0.98416668176651
            ],
            "max": [
                0.9596666693687439,
                0.9710000157356262,
                0.9779999852180481,
                0.9815000295639038,
                0.9838333129882812,
                0.984666645526886,
                0.9850000143051147,
                0.9850000143051147,
                0.9851666688919067,
                0.9866666793823242
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.9690555532773336,
                0.9785555402437845,
                0.9818889101346334,
                0.9831666747728983,
                0.9835555752118429,
                0.9843888878822327,
                0.9851666688919067,
                0.9848888913790385,
                0.9848333398501078,
                0.9852222204208374
            ],
            "min": [
                0.9676666855812073,
                0.9779999852180481,
                0.9815000295639038,
                0.9821666479110718,
                0.9831666946411133,
                0.9838333129882812,
                0.984499990940094,
                0.984666645526886,
                0.9838333129882812,
                0.984666645526886
            ],
            "max": [
                0.9713333249092102,
                0.9789999723434448,
                0.9826666712760925,
                0.98416668176651,
                0.984000027179718,
                0.9848333597183228,
                0.9856666922569275,
                0.9851666688919067,
                0.9856666922569275,
                0.9861666560173035
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.9570000171661377,
                0.9715555508931478,
                0.975944439570109,
                0.979111115137736,
                0.9812777837117513,
                0.983222226301829,
                0.984166661898295,
                0.9848888715108236,
                0.9851666688919067,
                0.9847777684529623
            ],
            "min": [
                0.9546666741371155,
                0.9710000157356262,
                0.9746666550636292,
                0.9776666760444641,
                0.9803333282470703,
                0.9819999933242798,
                0.9833333492279053,
                0.9838333129882812,
                0.984499990940094,
                0.9836666584014893
            ],
            "max": [
                0.9610000252723694,
                0.9721666574478149,
                0.9773333072662354,
                0.9801666736602783,
                0.9823333621025085,
                0.98416668176651,
                0.984666645526886,
                0.9854999780654907,
                0.9861666560173035,
                0.9863333106040955
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.9648333191871643,
                0.975777784983317,
                0.9807777802149454,
                0.9844444592793783,
                0.984666645526886,
                0.9849444429079691,
                0.9848888715108236,
                0.9842222332954407,
                0.9842222332954407,
                0.9853888948758444
            ],
            "min": [
                0.9624999761581421,
                0.9748333096504211,
                0.9781666398048401,
                0.9826666712760925,
                0.9838333129882812,
                0.984666645526886,
                0.984666645526886,
                0.9835000038146973,
                0.9833333492279053,
                0.9836666584014893
            ],
            "max": [
                0.9661666750907898,
                0.9766666889190674,
                0.9825000166893005,
                0.9858333468437195,
                0.9854999780654907,
                0.9851666688919067,
                0.9853333234786987,
                0.9850000143051147,
                0.9850000143051147,
                0.987333357334137
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.96361110607783,
                0.9763333201408386,
                0.9812777837117513,
                0.9832222064336141,
                0.984333316485087,
                0.9846111138661703,
                0.9853888948758444,
                0.985277791817983,
                0.9861666758855184,
                0.9858333269755045
            ],
            "min": [
                0.9596666693687439,
                0.9754999876022339,
                0.9791666865348816,
                0.9819999933242798,
                0.9838333129882812,
                0.984333336353302,
                0.9850000143051147,
                0.9848333597183228,
                0.9853333234786987,
                0.984666645526886
            ],
            "max": [
                0.968833327293396,
                0.9773333072662354,
                0.9835000038146973,
                0.984666645526886,
                0.984666645526886,
                0.9848333597183228,
                0.9856666922569275,
                0.9856666922569275,
                0.9866666793823242,
                0.9868333339691162
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.8517777721087137,
                0.9111111362775167,
                0.9307222366333008,
                0.9443888862927755,
                0.9531111121177673,
                0.9589444398880005,
                0.9627777536710104,
                0.9661666552225748,
                0.968666672706604,
                0.9708888928095499
            ],
            "min": [
                0.8479999899864197,
                0.9083333611488342,
                0.9268333315849304,
                0.940500020980835,
                0.9508333206176758,
                0.9571666717529297,
                0.9616666436195374,
                0.9643333554267883,
                0.9678333401679993,
                0.9696666598320007
            ],
            "max": [
                0.8583333492279053,
                0.9141666889190674,
                0.9331666827201843,
                0.9476666450500488,
                0.9556666612625122,
                0.9606666564941406,
                0.9649999737739563,
                0.9674999713897705,
                0.9693333506584167,
                0.971833348274231
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.9543333252271017,
                0.9725555578867594,
                0.9789444406827291,
                0.9818888902664185,
                0.983222226301829,
                0.984500010808309,
                0.9855555693308512,
                0.9860555330912272,
                0.9869444568951925,
                0.9872777660687765
            ],
            "min": [
                0.9486666917800903,
                0.9723333120346069,
                0.9783333539962769,
                0.981166660785675,
                0.9819999933242798,
                0.984000027179718,
                0.9850000143051147,
                0.9854999780654907,
                0.9865000247955322,
                0.9869999885559082
            ],
            "max": [
                0.9608333110809326,
                0.9728333353996277,
                0.9796666502952576,
                0.9826666712760925,
                0.984333336353302,
                0.9848333597183228,
                0.9858333468437195,
                0.9863333106040955,
                0.987666666507721,
                0.9878333210945129
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.8875555594762167,
                0.9440000057220459,
                0.9619999925295512,
                0.969777782758077,
                0.9736111164093018,
                0.9753888845443726,
                0.977222204208374,
                0.9793333411216736,
                0.9804444313049316,
                0.9813888867696127
            ],
            "min": [
                0.8798333406448364,
                0.9419999718666077,
                0.9603333473205566,
                0.968833327293396,
                0.9728333353996277,
                0.9745000004768372,
                0.9764999747276306,
                0.9791666865348816,
                0.9800000190734863,
                0.9808333516120911
            ],
            "max": [
                0.8971666693687439,
                0.9453333616256714,
                0.9631666541099548,
                0.9710000157356262,
                0.9741666913032532,
                0.9760000109672546,
                0.9778333306312561,
                0.9794999957084656,
                0.9806666374206543,
                0.9821666479110718
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.9667222102483114,
                0.9777777592341105,
                0.9826666712760925,
                0.9844444592793783,
                0.9855555693308512,
                0.985277791817983,
                0.9855555494626363,
                0.985611100991567,
                0.9843888878822327,
                0.9861666560173035
            ],
            "min": [
                0.965499997138977,
                0.9763333201408386,
                0.9808333516120911,
                0.9833333492279053,
                0.9848333597183228,
                0.98416668176651,
                0.9853333234786987,
                0.9854999780654907,
                0.9828333258628845,
                0.9853333234786987
            ],
            "max": [
                0.968999981880188,
                0.9796666502952576,
                0.984666645526886,
                0.9858333468437195,
                0.9861666560173035,
                0.9860000014305115,
                0.9858333468437195,
                0.9858333468437195,
                0.9865000247955322,
                0.9871666431427002
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};


const mnistValLossResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.12619942675034204,
                0.07916567971309026,
                0.06256932144363721,
                0.05323631937305132,
                0.047906732807556786,
                0.043712418526411057,
                0.04319955036044121,
                0.044678885489702225,
                0.04805607224504153,
                0.049765754491090775
            ],
            "min": [
                0.11366436630487442,
                0.07145363092422485,
                0.05589141324162483,
                0.04658551141619682,
                0.04297053441405296,
                0.04164635390043259,
                0.0390605553984642,
                0.03911251202225685,
                0.04145229980349541,
                0.04499252140522003
            ],
            "max": [
                0.1363162249326706,
                0.0869714543223381,
                0.07145042717456818,
                0.061567433178424835,
                0.053510405123233795,
                0.04750778526067734,
                0.047526951879262924,
                0.047970760613679886,
                0.05512003228068352,
                0.05314012989401817
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.1772312124570211,
                0.11339122553666432,
                0.0891210859020551,
                0.07629821946223576,
                0.0684485137462616,
                0.06190492585301399,
                0.057206115374962486,
                0.054259784519672394,
                0.051811633010705314,
                0.049857682238022484
            ],
            "min": [
                0.16986113786697388,
                0.10990486294031143,
                0.08756394684314728,
                0.07502356171607971,
                0.06618628650903702,
                0.05911574885249138,
                0.05520126223564148,
                0.0519900768995285,
                0.04908949136734009,
                0.0471043735742569
            ],
            "max": [
                0.18551596999168396,
                0.11702980846166611,
                0.09094106405973434,
                0.07783336937427521,
                0.07187327742576599,
                0.06593280285596848,
                0.06042280048131943,
                0.05681396648287773,
                0.053657710552215576,
                0.052023351192474365
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.10669007897377014,
                0.0656796544790268,
                0.05407727633913358,
                0.04953088363011678,
                0.04756174236536026,
                0.0483393557369709,
                0.04980577155947685,
                0.05298758919040362,
                0.053752437233924866,
                0.053203572829564415
            ],
            "min": [
                0.10207878798246384,
                0.0638783797621727,
                0.05061217397451401,
                0.048034895211458206,
                0.045773740857839584,
                0.04627138748764992,
                0.048802632838487625,
                0.05142485722899437,
                0.051999665796756744,
                0.05081497132778168
            ],
            "max": [
                0.11179964244365692,
                0.06761226803064346,
                0.05597657710313797,
                0.05197867006063461,
                0.05054030939936638,
                0.05171738192439079,
                0.0503276064991951,
                0.05466722697019577,
                0.05590089410543442,
                0.056765422224998474
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.1613130917151769,
                0.10092935959498088,
                0.0801289031902949,
                0.06831537435452144,
                0.06109219168623289,
                0.05765637382864952,
                0.05597223341464996,
                0.05523063366611799,
                0.05491760497291883,
                0.05557014172275861
            ],
            "min": [
                0.14656126499176025,
                0.09818573296070099,
                0.07768579572439194,
                0.0648617073893547,
                0.05771440640091896,
                0.05399670824408531,
                0.05242234840989113,
                0.050816114991903305,
                0.05093977972865105,
                0.0503767654299736
            ],
            "max": [
                0.17046210169792175,
                0.10291972756385803,
                0.0837772861123085,
                0.07395848631858826,
                0.0664530023932457,
                0.0636545866727829,
                0.06273328512907028,
                0.062028978019952774,
                0.059569645673036575,
                0.06014636158943176
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.10922010739644368,
                0.07232282807429631,
                0.054610442370176315,
                0.0482372355957826,
                0.04736413682500521,
                0.05110045398275057,
                0.05308098097642263,
                0.0487880694369475,
                0.050595272332429886,
                0.051838366935650505
            ],
            "min": [
                0.10714910179376602,
                0.06979282945394516,
                0.05334627628326416,
                0.04512433707714081,
                0.04313964769244194,
                0.043747808784246445,
                0.04515528306365013,
                0.04711441695690155,
                0.04978062957525253,
                0.04885844513773918
            ],
            "max": [
                0.1104336529970169,
                0.07575788348913193,
                0.055779799818992615,
                0.05196335166692734,
                0.049480926245450974,
                0.05812862142920494,
                0.06647984683513641,
                0.05119997635483742,
                0.05119847506284714,
                0.05349596589803696
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.1558588296175003,
                0.10414903610944748,
                0.07983266810576121,
                0.06616847217082977,
                0.057376994440952934,
                0.051897983998060226,
                0.04943531627456347,
                0.04783249522248904,
                0.04748150954643885,
                0.04614319776495298
            ],
            "min": [
                0.1476002037525177,
                0.10180727392435074,
                0.07629449665546417,
                0.06284526735544205,
                0.054782968014478683,
                0.049863968044519424,
                0.046940989792346954,
                0.044872384518384933,
                0.04380263760685921,
                0.04376134276390076
            ],
            "max": [
                0.16059713065624237,
                0.10591943562030792,
                0.08605091273784637,
                0.07187261432409286,
                0.0614144504070282,
                0.055461134761571884,
                0.05284490808844566,
                0.051698584109544754,
                0.05100291967391968,
                0.04764730855822563
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.10488478342692058,
                0.07004974782466888,
                0.058482807129621506,
                0.05332367867231369,
                0.05033227056264877,
                0.0492553673684597,
                0.04879425341884295,
                0.049631547182798386,
                0.050624034057060875,
                0.04952487722039223
            ],
            "min": [
                0.10105279833078384,
                0.06862673163414001,
                0.05690915510058403,
                0.05302504450082779,
                0.04960352182388306,
                0.04751632735133171,
                0.04685284569859505,
                0.04900455102324486,
                0.04966689646244049,
                0.04885576292872429
            ],
            "max": [
                0.10822616517543793,
                0.07128908485174179,
                0.0593397282063961,
                0.05357405170798302,
                0.05090615153312683,
                0.051605451852083206,
                0.050940949469804764,
                0.05002777650952339,
                0.05212399363517761,
                0.05015571415424347
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.1542690247297287,
                0.10134013742208481,
                0.08228247612714767,
                0.0710611343383789,
                0.06092834721008936,
                0.054061900824308395,
                0.05114033197363218,
                0.049323281894127526,
                0.04963548481464386,
                0.05182759712139765
            ],
            "min": [
                0.1390601247549057,
                0.096076101064682,
                0.07614532858133316,
                0.06749220937490463,
                0.05806073546409607,
                0.05135714262723923,
                0.04776395484805107,
                0.0466851107776165,
                0.046851154416799545,
                0.04849197342991829
            ],
            "max": [
                0.16245396435260773,
                0.10699021071195602,
                0.08821951597929001,
                0.07653425633907318,
                0.06601182371377945,
                0.05901814624667168,
                0.056521154940128326,
                0.0543353334069252,
                0.053816117346286774,
                0.05717521160840988
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.12094604223966599,
                0.08308609575033188,
                0.06172355512777964,
                0.05183386181791624,
                0.04855474457144737,
                0.04745303342739741,
                0.048611617336670555,
                0.05157859375079473,
                0.05364164089163145,
                0.052782987554868065
            ],
            "min": [
                0.11690033227205276,
                0.07921996712684631,
                0.05424031242728233,
                0.04559672996401787,
                0.04472887143492699,
                0.044727545231580734,
                0.045786358416080475,
                0.04550197720527649,
                0.048239175230264664,
                0.04780828207731247
            ],
            "max": [
                0.12566804885864258,
                0.08687149733304977,
                0.0724954679608345,
                0.06155037507414818,
                0.05528710409998894,
                0.05038641393184662,
                0.05102618411183357,
                0.055189259350299835,
                0.05664748698472977,
                0.05689551308751106
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.1328887070218722,
                0.08146846046050389,
                0.06299355750282605,
                0.05401017144322395,
                0.04962701350450516,
                0.04811985666553179,
                0.04687595491607984,
                0.04781629890203476,
                0.04674715797106425,
                0.04936161388953527
            ],
            "min": [
                0.12015163153409958,
                0.07917092740535736,
                0.058925826102495193,
                0.049992356449365616,
                0.04712117835879326,
                0.04714343324303627,
                0.04647963121533394,
                0.04597727954387665,
                0.044606998562812805,
                0.04362883418798447
            ],
            "max": [
                0.14105498790740967,
                0.08301323652267456,
                0.06748052686452866,
                0.05757604539394379,
                0.052563589066267014,
                0.0498763844370842,
                0.047654952853918076,
                0.049922723323106766,
                0.04847769811749458,
                0.05440957099199295
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.5672600070635477,
                0.3096115092436473,
                0.23175460596879324,
                0.18613471587498984,
                0.15608886877695718,
                0.13550582031408945,
                0.12060381472110748,
                0.1092379167675972,
                0.10021633903185527,
                0.09281370788812637
            ],
            "min": [
                0.5565234422683716,
                0.2967628538608551,
                0.21811842918395996,
                0.1727316677570343,
                0.14404557645320892,
                0.1251407414674759,
                0.11150912195444107,
                0.10083059966564178,
                0.09180999547243118,
                0.08390342444181442
            ],
            "max": [
                0.5815536975860596,
                0.32020193338394165,
                0.24309873580932617,
                0.1973387449979782,
                0.1664576679468155,
                0.14484846591949463,
                0.1287873387336731,
                0.11628848314285278,
                0.10637366026639938,
                0.0983792394399643
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.15431229770183563,
                0.09185852358738582,
                0.06771828979253769,
                0.05726664885878563,
                0.05230613177021345,
                0.0488618848224481,
                0.04708096385002136,
                0.04505583395560583,
                0.04381141811609268,
                0.04533632968862852
            ],
            "min": [
                0.13756698369979858,
                0.08759374916553497,
                0.0665237233042717,
                0.05392036959528923,
                0.04885708540678024,
                0.04673383757472038,
                0.04510606825351715,
                0.04327782243490219,
                0.04185838624835014,
                0.04175927862524986
            ],
            "max": [
                0.16912829875946045,
                0.09424309432506561,
                0.06971299648284912,
                0.059085287153720856,
                0.054561976343393326,
                0.050389423966407776,
                0.04819440841674805,
                0.04600689187645912,
                0.04527072235941887,
                0.04837838187813759
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.4656789004802704,
                0.20302883287270865,
                0.13852287332216898,
                0.10896091411511104,
                0.09178688873847325,
                0.08029181758562724,
                0.07204214483499527,
                0.06603293865919113,
                0.06155428166190783,
                0.05819039543469747
            ],
            "min": [
                0.44687560200691223,
                0.19358983635902405,
                0.13315461575984955,
                0.10479916632175446,
                0.08825035393238068,
                0.07756046950817108,
                0.07004063576459885,
                0.06391577422618866,
                0.0589318610727787,
                0.05548413097858429
            ],
            "max": [
                0.4898887872695923,
                0.211032435297966,
                0.1426382213830948,
                0.11239098012447357,
                0.09488379210233688,
                0.08329780399799347,
                0.07528180629014969,
                0.0695604681968689,
                0.06525710225105286,
                0.061918508261442184
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.11737960080305736,
                0.07355879495541255,
                0.056379189093907676,
                0.05012217412392298,
                0.04918695613741875,
                0.049858724077542625,
                0.04930633306503296,
                0.05291237557927767,
                0.057529949893554054,
                0.05050451805194219
            ],
            "min": [
                0.11427632719278336,
                0.07058145850896835,
                0.05303948000073433,
                0.04695543274283409,
                0.04442577436566353,
                0.04486033692955971,
                0.04516983404755592,
                0.04663495346903801,
                0.056220825761556625,
                0.04549218714237213
            ],
            "max": [
                0.12050799280405045,
                0.07516440004110336,
                0.05911790952086449,
                0.05603586509823799,
                0.0572027787566185,
                0.05598888546228409,
                0.05286209657788277,
                0.05988755449652672,
                0.05924905836582184,
                0.05798704922199249
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};




const mnistTestResults = {
    "labels": [
        "Average Pooling + ELU",
        "Average Pooling + GELU",
        "Average Pooling + Leaky ReLU",
        "Average Pooling + ReLU",
        "Average Pooling + Logistic",
        "Average Pooling + Swish",
        "Average Pooling + Tanh",
        "Max Pooling + ELU",
        "Max Pooling + GELU",
        "Max Pooling + Leaky ReLU",
        "Max Pooling + ReLU",
        "Max Pooling + Logistic",
        "Max Pooling + Swish",
        "Max Pooling + Tanh"
    ],
    "datasets": [
        {
            "label": "Test Accuracy",
            "data": [
                0.9861666560173035,
                0.9883333245913187,
                0.9881999890009562,
                0.9877000053723654,
                0.9719000061353048,
                0.9862666726112366,
                0.9847333431243896,
                0.9869000116984049,
                0.9875333309173584,
                0.9883000055948893,
                0.9887999892234802,
                0.9842333197593689,
                0.9886333346366882,
                0.9874333341916403
            ],
            "min": [
                0.9854999780654907,
                0.9872999787330627,
                0.9876999855041504,
                0.9872000217437744,
                0.9710000157356262,
                0.9846000075340271,
                0.9843000173568726,
                0.9857000112533569,
                0.9858999848365784,
                0.9872999787330627,
                0.9873999953269958,
                0.9836999773979187,
                0.9883999824523926,
                0.9865000247955322
            ],
            "max": [
                0.9872999787330627,
                0.9901999831199646,
                0.9889000058174133,
                0.988099992275238,
                0.972599983215332,
                0.9876999855041504,
                0.9851999878883362,
                0.9876000285148621,
                0.9883999824523926,
                0.9900000095367432,
                0.9894999861717224,
                0.9848999977111816,
                0.9889000058174133,
                0.9884999990463257
            ]
        }
    ]
} ;
















fashionValAccuracyResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.6612777908643087,
                0.7398333549499512,
                0.762500007947286,
                0.7801111141840616,
                0.7974999944368998,
                0.8096111019452413,
                0.8227222164471945,
                0.832277774810791,
                0.8397777875264486,
                0.8451666633288065
            ],
            "min": [
                0.6543333530426025,
                0.7381666898727417,
                0.7605000138282776,
                0.7726666927337646,
                0.7914999723434448,
                0.8013333082199097,
                0.8133333325386047,
                0.8263333439826965,
                0.8355000019073486,
                0.840499997138977
            ],
            "max": [
                0.6728333234786987,
                0.7406666874885559,
                0.7661666870117188,
                0.7893333435058594,
                0.8075000047683716,
                0.8233333230018616,
                0.8349999785423279,
                0.840833306312561,
                0.8475000262260437,
                0.8523333072662354
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.6574999888737997,
                0.7205555637677511,
                0.7417222261428833,
                0.7608333230018616,
                0.7777222196261088,
                0.7919444441795349,
                0.8062222202618917,
                0.81550000111262,
                0.8224999904632568,
                0.8277222315470377
            ],
            "min": [
                0.6524999737739563,
                0.718999981880188,
                0.7366666793823242,
                0.7568333148956299,
                0.7731666564941406,
                0.7868333458900452,
                0.8033333420753479,
                0.812166690826416,
                0.8199999928474426,
                0.8238333463668823
            ],
            "max": [
                0.6654999852180481,
                0.7233333587646484,
                0.7448333501815796,
                0.7668333053588867,
                0.7860000133514404,
                0.8009999990463257,
                0.8109999895095825,
                0.8190000057220459,
                0.8240000009536743,
                0.8314999938011169
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.792555570602417,
                0.8263333439826965,
                0.8461666901906332,
                0.8595555623372396,
                0.8689444462458292,
                0.8769999941190084,
                0.8812777797381083,
                0.8857777714729309,
                0.8900555570920309,
                0.8926666776339213
            ],
            "min": [
                0.7701666951179504,
                0.8134999871253967,
                0.8401666879653931,
                0.8544999957084656,
                0.8640000224113464,
                0.8740000128746033,
                0.8755000233650208,
                0.8824999928474426,
                0.8853333592414856,
                0.8884999752044678
            ],
            "max": [
                0.8048333525657654,
                0.8343333601951599,
                0.8500000238418579,
                0.8633333444595337,
                0.8726666569709778,
                0.8803333044052124,
                0.887499988079071,
                0.89083331823349,
                0.8930000066757202,
                0.8951666951179504
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.8003888924916586,
                0.8353888789812723,
                0.8493888775507609,
                0.8635555307070414,
                0.8727777798970541,
                0.8797777891159058,
                0.886388878027598,
                0.8911666671435038,
                0.8935555418332418,
                0.8961666822433472
            ],
            "min": [
                0.7891666889190674,
                0.8328333497047424,
                0.8471666574478149,
                0.8613333106040955,
                0.8698333501815796,
                0.8765000104904175,
                0.8833333253860474,
                0.887499988079071,
                0.890999972820282,
                0.8939999938011169
            ],
            "max": [
                0.8109999895095825,
                0.8399999737739563,
                0.8531666398048401,
                0.8671666383743286,
                0.878333330154419,
                0.8861666917800903,
                0.8901666402816772,
                0.8939999938011169,
                0.8955000042915344,
                0.8976666927337646
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.7908888856569926,
                0.8286110957463583,
                0.8422222137451172,
                0.8569444417953491,
                0.8700000246365865,
                0.878333330154419,
                0.8829444448153178,
                0.886555552482605,
                0.8893888791402181,
                0.8906110922495524
            ],
            "min": [
                0.7873333096504211,
                0.8233333230018616,
                0.8330000042915344,
                0.8481666445732117,
                0.8665000200271606,
                0.8736666440963745,
                0.878333330154419,
                0.8833333253860474,
                0.8858333230018616,
                0.8868333101272583
            ],
            "max": [
                0.7944999933242798,
                0.8341666460037231,
                0.8473333120346069,
                0.8648333549499512,
                0.8738333582878113,
                0.8813333511352539,
                0.8865000009536743,
                0.8920000195503235,
                0.8958333134651184,
                0.8974999785423279
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.8411666552225748,
                0.8683333396911621,
                0.8785555561383566,
                0.8864444494247437,
                0.8911111156145731,
                0.8956666787465414,
                0.8991111119588217,
                0.9007222056388855,
                0.9021111130714417,
                0.9036111036936442
            ],
            "min": [
                0.8356666564941406,
                0.8644999861717224,
                0.875,
                0.8821666836738586,
                0.8891666531562805,
                0.8943333625793457,
                0.8980000019073486,
                0.8998333215713501,
                0.9004999995231628,
                0.9006666541099548
            ],
            "max": [
                0.8446666598320007,
                0.8705000281333923,
                0.8833333253860474,
                0.890666663646698,
                0.893666684627533,
                0.8973333239555359,
                0.8998333215713501,
                0.9014999866485596,
                0.902999997138977,
                0.9056666493415833
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.8021666606267294,
                0.8401666680971781,
                0.8586111267407736,
                0.870555559794108,
                0.8783333500226339,
                0.88527778784434,
                0.8892222245534261,
                0.8916110992431641,
                0.8946666717529297,
                0.895888884862264
            ],
            "min": [
                0.797166645526886,
                0.8370000123977661,
                0.8560000061988831,
                0.8671666383743286,
                0.875,
                0.8821666836738586,
                0.8878333568572998,
                0.8898333311080933,
                0.8923333287239075,
                0.893666684627533
            ],
            "max": [
                0.8103333115577698,
                0.8446666598320007,
                0.862333357334137,
                0.8740000128746033,
                0.8820000290870667,
                0.8871666789054871,
                0.890500009059906,
                0.8934999704360962,
                0.8976666927337646,
                0.8981666564941406
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.8068333268165588,
                0.8369999925295512,
                0.8517222205797831,
                0.8580000201861063,
                0.8657222191492716,
                0.8736111124356588,
                0.8797221978505453,
                0.8827222386995951,
                0.8856666485468546,
                0.8877222140630087
            ],
            "min": [
                0.8038333058357239,
                0.8339999914169312,
                0.8486666679382324,
                0.8541666865348816,
                0.862500011920929,
                0.8723333477973938,
                0.8793333172798157,
                0.8821666836738586,
                0.8849999904632568,
                0.8865000009536743
            ],
            "max": [
                0.8125,
                0.8424999713897705,
                0.8551666736602783,
                0.8608333468437195,
                0.8684999942779541,
                0.8761666417121887,
                0.8803333044052124,
                0.8838333487510681,
                0.8859999775886536,
                0.8889999985694885
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.8111666440963745,
                0.8423888882001241,
                0.8646111090977987,
                0.8772777915000916,
                0.8845555583635966,
                0.8888333439826965,
                0.8930000066757202,
                0.8955555558204651,
                0.8976111014684042,
                0.8991111318270365
            ],
            "min": [
                0.8013333082199097,
                0.8349999785423279,
                0.8621666431427002,
                0.8765000104904175,
                0.8813333511352539,
                0.8863333463668823,
                0.8913333415985107,
                0.8945000171661377,
                0.8973333239555359,
                0.8978333473205566
            ],
            "max": [
                0.8169999718666077,
                0.8476666808128357,
                0.8665000200271606,
                0.8788333535194397,
                0.887499988079071,
                0.8913333415985107,
                0.8960000276565552,
                0.8974999785423279,
                0.8980000019073486,
                0.9010000228881836
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.7753888765970866,
                0.8172222375869751,
                0.8402222196261088,
                0.8539999922116598,
                0.8641666571299235,
                0.87199999888738,
                0.8764999906222025,
                0.8810000022252401,
                0.8832777738571167,
                0.8858888943990072
            ],
            "min": [
                0.7601666450500488,
                0.8108333349227905,
                0.8398333191871643,
                0.8529999852180481,
                0.8629999756813049,
                0.871833324432373,
                0.874666690826416,
                0.8768333196640015,
                0.8803333044052124,
                0.8821666836738586
            ],
            "max": [
                0.7871666550636292,
                0.8236666917800903,
                0.840499997138977,
                0.8553333282470703,
                0.8651666641235352,
                0.8721666932106018,
                0.8794999718666077,
                0.8848333358764648,
                0.8866666555404663,
                0.8891666531562805
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.8190000057220459,
                0.8443333307902018,
                0.85488889614741,
                0.864555557568868,
                0.8726111253102621,
                0.878333310286204,
                0.8819999893506368,
                0.8842222094535828,
                0.8855555454889933,
                0.8877222140630087
            ],
            "min": [
                0.815666675567627,
                0.8431666493415833,
                0.8518333435058594,
                0.8633333444595337,
                0.8723333477973938,
                0.8744999766349792,
                0.8778333067893982,
                0.8816666603088379,
                0.8830000162124634,
                0.887499988079071
            ],
            "max": [
                0.824999988079071,
                0.8450000286102295,
                0.8568333387374878,
                0.8656666874885559,
                0.8730000257492065,
                0.8811666369438171,
                0.8849999904632568,
                0.8866666555404663,
                0.887666642665863,
                0.8881666660308838
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.8177777727444967,
                0.847000002861023,
                0.8634999990463257,
                0.8695555528004965,
                0.8773888746897379,
                0.8851666649182638,
                0.8904444575309753,
                0.8936111132303873,
                0.8964444597562155,
                0.8987222115198771
            ],
            "min": [
                0.815833330154419,
                0.8428333401679993,
                0.8615000247955322,
                0.8681666851043701,
                0.8761666417121887,
                0.8808333277702332,
                0.8870000243186951,
                0.89083331823349,
                0.893833339214325,
                0.8964999914169312
            ],
            "max": [
                0.8190000057220459,
                0.8495000004768372,
                0.8653333187103271,
                0.8711666464805603,
                0.878333330154419,
                0.890666663646698,
                0.8948333263397217,
                0.8980000019073486,
                0.9010000228881836,
                0.903166651725769
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.8261666695276896,
                0.8579444487889608,
                0.8711111148198446,
                0.8796666661898295,
                0.8853333393732706,
                0.890666663646698,
                0.895722230275472,
                0.8985555569330851,
                0.9017777840296427,
                0.9028333425521851
            ],
            "min": [
                0.8183333277702332,
                0.8575000166893005,
                0.8691666722297668,
                0.8734999895095825,
                0.8798333406448364,
                0.8848333358764648,
                0.8920000195503235,
                0.8949999809265137,
                0.8976666927337646,
                0.9001666903495789
            ],
            "max": [
                0.831333339214325,
                0.8583333492279053,
                0.8731666803359985,
                0.8863333463668823,
                0.8921666741371155,
                0.8974999785423279,
                0.8998333215713501,
                0.9020000100135803,
                0.9048333168029785,
                0.9053333401679993
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.8402777711550394,
                0.8660555680592855,
                0.8762222329775492,
                0.8837222258249918,
                0.890999972820282,
                0.8959444562594095,
                0.8990000089009603,
                0.9008888999621073,
                0.9021110932032267,
                0.9032777746518453
            ],
            "min": [
                0.8321666717529297,
                0.8643333315849304,
                0.8725000023841858,
                0.8818333148956299,
                0.8884999752044678,
                0.8943333625793457,
                0.8978333473205566,
                0.9003333449363708,
                0.9013333320617676,
                0.9018333554267883
            ],
            "max": [
                0.8448333144187927,
                0.8673333525657654,
                0.8798333406448364,
                0.8865000009536743,
                0.8934999704360962,
                0.8980000019073486,
                0.8996666669845581,
                0.9011666774749756,
                0.903333306312561,
                0.9049999713897705
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
} ;



const fashionValLossResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.9108455379803976,
                0.685562789440155,
                0.6033263603846232,
                0.558192233244578,
                0.5216932197411855,
                0.49192553758621216,
                0.4667289157708486,
                0.44615184267361957,
                0.42981940507888794,
                0.41642435391743976
            ],
            "min": [
                0.9066252708435059,
                0.6837396025657654,
                0.590347170829773,
                0.5398597121238708,
                0.4996151626110077,
                0.47006505727767944,
                0.4479837715625763,
                0.4295961856842041,
                0.4140452444553375,
                0.4005947709083557
            ],
            "max": [
                0.9155545830726624,
                0.6869245767593384,
                0.6135798692703247,
                0.5718332529067993,
                0.5372830033302307,
                0.5056606531143188,
                0.4782140851020813,
                0.4564533233642578,
                0.43975630402565,
                0.42668408155441284
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.9252581000328064,
                0.7376193801561991,
                0.6540380716323853,
                0.6019549171129862,
                0.5612032214800516,
                0.5268462896347046,
                0.49706120292345685,
                0.47430582841237384,
                0.4581144352753957,
                0.44528113802274066
            ],
            "min": [
                0.9170846939086914,
                0.7353536486625671,
                0.6488755941390991,
                0.5891491174697876,
                0.5453371405601501,
                0.5121003985404968,
                0.48696354031562805,
                0.4692716598510742,
                0.45454493165016174,
                0.4409104287624359
            ],
            "max": [
                0.931177020072937,
                0.7412652969360352,
                0.6613078713417053,
                0.6135820746421814,
                0.5729741454124451,
                0.536405086517334,
                0.5040923953056335,
                0.48062101006507874,
                0.46390026807785034,
                0.4505428075790405
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.5505420764287313,
                0.4588637948036194,
                0.40559600790341693,
                0.37361210584640503,
                0.3493130107720693,
                0.33024681607882184,
                0.3167734642823537,
                0.3067913055419922,
                0.2983055114746094,
                0.2913974126180013
            ],
            "min": [
                0.5248768925666809,
                0.43907999992370605,
                0.3968988358974457,
                0.364891916513443,
                0.34022393822669983,
                0.3219999074935913,
                0.30968424677848816,
                0.30104565620422363,
                0.29421383142471313,
                0.28674355149269104
            ],
            "max": [
                0.5931333899497986,
                0.4896678030490875,
                0.4140239655971527,
                0.3798598349094391,
                0.35584163665771484,
                0.33496367931365967,
                0.32076433300971985,
                0.310158371925354,
                0.30343687534332275,
                0.2989192008972168
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.5418833096822103,
                0.4468015333016713,
                0.404000182946523,
                0.3727671305338542,
                0.349529504776001,
                0.3323316276073456,
                0.316579004128774,
                0.3062654435634613,
                0.29821956157684326,
                0.2899126311143239
            ],
            "min": [
                0.5224846005439758,
                0.43742355704307556,
                0.3958894908428192,
                0.36459070444107056,
                0.34078940749168396,
                0.32620465755462646,
                0.31336885690689087,
                0.30379000306129456,
                0.295861154794693,
                0.2870127260684967
            ],
            "max": [
                0.5674875378608704,
                0.45384693145751953,
                0.40878328680992126,
                0.3783140480518341,
                0.355431467294693,
                0.3370167911052704,
                0.32046908140182495,
                0.3101751208305359,
                0.3012832999229431,
                0.2947002649307251
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.5531886617342631,
                0.46348440647125244,
                0.4220326244831085,
                0.3919651408990224,
                0.3649478455384572,
                0.34003695845603943,
                0.32923583189646405,
                0.31317217151323956,
                0.3045509656270345,
                0.2984118362267812
            ],
            "min": [
                0.5409597754478455,
                0.4593382477760315,
                0.4120306372642517,
                0.3746366500854492,
                0.35300007462501526,
                0.32871636748313904,
                0.317157506942749,
                0.3005777597427368,
                0.28965818881988525,
                0.28065043687820435
            ],
            "max": [
                0.559342622756958,
                0.46942147612571716,
                0.43519625067710876,
                0.4028940796852112,
                0.3740430176258087,
                0.3469029664993286,
                0.34154123067855835,
                0.3251902461051941,
                0.316876620054245,
                0.31036198139190674
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.4330537219842275,
                0.3653929531574249,
                0.33393706878026325,
                0.3133823573589325,
                0.2992001672585805,
                0.28835467497507733,
                0.2801300585269928,
                0.27436010042826336,
                0.27014995614687604,
                0.2674317955970764
            ],
            "min": [
                0.4272184669971466,
                0.3611328601837158,
                0.3252287209033966,
                0.30519720911979675,
                0.2921989858150482,
                0.2830308973789215,
                0.27638426423072815,
                0.2721031606197357,
                0.2687961161136627,
                0.26444196701049805
            ],
            "max": [
                0.44104519486427307,
                0.37336277961730957,
                0.3412992060184479,
                0.31868356466293335,
                0.30439481139183044,
                0.2929229140281677,
                0.28334882855415344,
                0.27640053629875183,
                0.27151191234588623,
                0.26947227120399475
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.5178378621737162,
                0.4227625330289205,
                0.37850915392239887,
                0.35034318765004474,
                0.32904746135075885,
                0.3125107487042745,
                0.3001736303170522,
                0.2914284865061442,
                0.285120149453481,
                0.28061837951342267
            ],
            "min": [
                0.4920903444290161,
                0.41887712478637695,
                0.37554916739463806,
                0.3457646369934082,
                0.3240290582180023,
                0.3077390789985657,
                0.29603901505470276,
                0.28770047426223755,
                0.2817848026752472,
                0.2775490880012512
            ],
            "max": [
                0.5429872870445251,
                0.4267042279243469,
                0.38114529848098755,
                0.3544520139694214,
                0.33262988924980164,
                0.3150096535682678,
                0.30308806896209717,
                0.2940391004085541,
                0.2874496579170227,
                0.28290534019470215
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.527640680472056,
                0.441514511903127,
                0.40506452322006226,
                0.38485458493232727,
                0.3661252458890279,
                0.3479115565617879,
                0.33296506603558856,
                0.3217721978823344,
                0.3137624263763428,
                0.3082401156425476
            ],
            "min": [
                0.5196043848991394,
                0.4338149428367615,
                0.397676020860672,
                0.38134732842445374,
                0.362008661031723,
                0.3448319137096405,
                0.33072781562805176,
                0.3190036118030548,
                0.3100890815258026,
                0.30373457074165344
            ],
            "max": [
                0.532247006893158,
                0.44560229778289795,
                0.4119146764278412,
                0.3913320004940033,
                0.37153756618499756,
                0.3506675660610199,
                0.33423343300819397,
                0.32381588220596313,
                0.31694963574409485,
                0.3118806481361389
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.5051066180070242,
                0.4163934787114461,
                0.36437896887461346,
                0.3339342772960663,
                0.31510741511980694,
                0.3017777105172475,
                0.29195065299669903,
                0.28484036525090534,
                0.2799217899640401,
                0.2770159641901652
            ],
            "min": [
                0.47890380024909973,
                0.40561622381210327,
                0.36229121685028076,
                0.3311876952648163,
                0.3119937479496002,
                0.2994462251663208,
                0.29092666506767273,
                0.2834545969963074,
                0.2786296308040619,
                0.2751302123069763
            ],
            "max": [
                0.5291413068771362,
                0.43150249123573303,
                0.3664366602897644,
                0.3356999158859253,
                0.3175751268863678,
                0.3031574785709381,
                0.2936491370201111,
                0.2864760458469391,
                0.2810121774673462,
                0.2800208032131195
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.5875493486722311,
                0.48235343893369037,
                0.4223095675309499,
                0.38826526204744977,
                0.3624764581521352,
                0.34349791208902997,
                0.3301076789697011,
                0.3206527729829152,
                0.31311623255411786,
                0.30633020401000977
            ],
            "min": [
                0.5646381974220276,
                0.46368834376335144,
                0.41950640082359314,
                0.38669654726982117,
                0.3575018346309662,
                0.3367466628551483,
                0.32317569851875305,
                0.31371191143989563,
                0.30585700273513794,
                0.29946044087409973
            ],
            "max": [
                0.6105213165283203,
                0.5030595660209656,
                0.42503026127815247,
                0.390951931476593,
                0.36632832884788513,
                0.3479992151260376,
                0.334214448928833,
                0.32428160309791565,
                0.3170885145664215,
                0.3110598623752594
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.5016414523124695,
                0.4324059883753459,
                0.40159852306048077,
                0.37311508258183795,
                0.3514457046985626,
                0.3365606168905894,
                0.32565778493881226,
                0.31764569878578186,
                0.31176936626434326,
                0.307415892680486
            ],
            "min": [
                0.49038606882095337,
                0.43037524819374084,
                0.3980858623981476,
                0.3706606924533844,
                0.34743449091911316,
                0.3294755518436432,
                0.31776875257492065,
                0.3107964098453522,
                0.30686965584754944,
                0.30502671003341675
            ],
            "max": [
                0.5082792043685913,
                0.4352462887763977,
                0.40641650557518005,
                0.3763788938522339,
                0.3538377583026886,
                0.3401608467102051,
                0.32988229393959045,
                0.32143744826316833,
                0.31463339924812317,
                0.30898380279541016
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.4927713672320048,
                0.4151562253634135,
                0.37170423070589703,
                0.3499605854352315,
                0.3290444314479828,
                0.3108974099159241,
                0.2985908289750417,
                0.29093311230341595,
                0.28494234879811603,
                0.2788947323958079
            ],
            "min": [
                0.4896148145198822,
                0.4095754027366638,
                0.3680529296398163,
                0.34369155764579773,
                0.3216305375099182,
                0.29802611470222473,
                0.2901143431663513,
                0.2817559242248535,
                0.2729544937610626,
                0.2676273286342621
            ],
            "max": [
                0.49591532349586487,
                0.4226410388946533,
                0.3789932429790497,
                0.3587605059146881,
                0.3356703817844391,
                0.3181536793708801,
                0.3037773370742798,
                0.2957715392112732,
                0.2950771152973175,
                0.2887245714664459
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.4749420682589213,
                0.38975722591082257,
                0.3569915195306142,
                0.3302123447259267,
                0.31216901540756226,
                0.29887444774309796,
                0.2863469620545705,
                0.27831290165583294,
                0.2737671434879303,
                0.269585261742274
            ],
            "min": [
                0.46211275458335876,
                0.38336166739463806,
                0.35619449615478516,
                0.31893065571784973,
                0.29838821291923523,
                0.28311455249786377,
                0.27218642830848694,
                0.26543229818344116,
                0.26171526312828064,
                0.2594749331474304
            ],
            "max": [
                0.48610126972198486,
                0.3937583863735199,
                0.3575882017612457,
                0.33913546800613403,
                0.3232864439487457,
                0.3105573058128357,
                0.2937498986721039,
                0.28497546911239624,
                0.2811009883880615,
                0.2786897122859955
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.4399597942829132,
                0.3709809184074402,
                0.34039483467737836,
                0.31829797228177387,
                0.30130548278490704,
                0.2886962890625,
                0.27999281883239746,
                0.2745942771434784,
                0.2709290583928426,
                0.2683817545572917
            ],
            "min": [
                0.4337785243988037,
                0.36636242270469666,
                0.3376534879207611,
                0.314309686422348,
                0.2969963550567627,
                0.2845897078514099,
                0.2766002416610718,
                0.2721618115901947,
                0.26943665742874146,
                0.26676738262176514
            ],
            "max": [
                0.4488564431667328,
                0.3750970959663391,
                0.34200870990753174,
                0.32218846678733826,
                0.30663925409317017,
                0.29410606622695923,
                0.28457221388816833,
                0.2783697545528412,
                0.2738223075866699,
                0.27074670791625977
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};






const fashionTestResults = {
    "labels": [
        "Average Pooling + ELU",
        "Average Pooling + GELU",
        "Average Pooling + Leaky ReLU",
        "Average Pooling + ReLU",
        "Average Pooling + Logistic",
        "Average Pooling + Swish",
        "Average Pooling + Tanh",
        "Max Pooling + ELU",
        "Max Pooling + GELU",
        "Max Pooling + Leaky ReLU",
        "Max Pooling + ReLU",
        "Max Pooling + Logistic",
        "Max Pooling + Swish",
        "Max Pooling + Tanh"
    ],
    "datasets": [
        {
            "label": "Test Accuracy",
            "data": [
                0.874833345413208,
                0.8773666620254517,
                0.8805999954541525,
                0.8773000041643778,
                0.8148333430290222,
                0.871399998664856,
                0.8759666681289673,
                0.8898666699727377,
                0.8878333369890848,
                0.8891333341598511,
                0.88783331712087,
                0.8314999938011169,
                0.8841333190600077,
                0.8918000062306722
            ],
            "min": [
                0.8707000017166138,
                0.8745999932289124,
                0.8792999982833862,
                0.8725000023841858,
                0.8108000159263611,
                0.868399977684021,
                0.873199999332428,
                0.888700008392334,
                0.8873000144958496,
                0.8859999775886536,
                0.8863999843597412,
                0.8263999819755554,
                0.8822000026702881,
                0.8907999992370605
            ],
            "max": [
                0.8769000172615051,
                0.8810999989509583,
                0.8827999830245972,
                0.8842999935150146,
                0.819599986076355,
                0.8761000037193298,
                0.880299985408783,
                0.8914999961853027,
                0.8883000016212463,
                0.8919000029563904,
                0.8899999856948853,
                0.8414000272750854,
                0.8852999806404114,
                0.8934000134468079
            ]
        }
    ]
};



const kmnistValAccuracyResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.9027222196261088,
                0.9369444449742635,
                0.9501110911369324,
                0.9550555547078451,
                0.9596110979715983,
                0.9620555440584818,
                0.9646111130714417,
                0.96361110607783,
                0.9647777875264486,
                0.9629999995231628
            ],
            "min": [
                0.9008333086967468,
                0.9348333477973938,
                0.9476666450500488,
                0.9526666402816772,
                0.9581666588783264,
                0.9599999785423279,
                0.9635000228881836,
                0.9620000123977661,
                0.9626666903495789,
                0.9611666798591614
            ],
            "max": [
                0.9036666750907898,
                0.940666675567627,
                0.95333331823349,
                0.9595000147819519,
                0.9623333215713501,
                0.9641666412353516,
                0.965833306312561,
                0.9664999842643738,
                0.9681666493415833,
                0.9663333296775818
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.9166110952695211,
                0.9435000022252401,
                0.9536110957463583,
                0.9578333497047424,
                0.9617777864138285,
                0.9646111130714417,
                0.9657777746518453,
                0.9670555392901102,
                0.9682777722676595,
                0.9696111083030701
            ],
            "min": [
                0.9120000004768372,
                0.9416666626930237,
                0.9526666402816772,
                0.9573333263397217,
                0.9593333601951599,
                0.9618333578109741,
                0.9616666436195374,
                0.9646666646003723,
                0.9660000205039978,
                0.9683333039283752
            ],
            "max": [
                0.9196666479110718,
                0.9448333382606506,
                0.9541666507720947,
                0.9585000276565552,
                0.9629999995231628,
                0.9664999842643738,
                0.968500018119812,
                0.9683333039283752,
                0.9698333144187927,
                0.9704999923706055
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.8892222245534261,
                0.9282222390174866,
                0.9438333312670389,
                0.9532222151756287,
                0.9572222232818604,
                0.9612222115198771,
                0.9623333215713501,
                0.964222232500712,
                0.9662777980168661,
                0.9668889045715332
            ],
            "min": [
                0.8870000243186951,
                0.9258333444595337,
                0.9383333325386047,
                0.9481666684150696,
                0.9520000219345093,
                0.9553333520889282,
                0.9566666483879089,
                0.9606666564941406,
                0.9636666774749756,
                0.9653333425521851
            ],
            "max": [
                0.890666663646698,
                0.9313333630561829,
                0.9476666450500488,
                0.9558333158493042,
                0.9616666436195374,
                0.9641666412353516,
                0.9663333296775818,
                0.9676666855812073,
                0.9700000286102295,
                0.9700000286102295
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.9185555577278137,
                0.9459444483121237,
                0.9561110933621725,
                0.9612777829170227,
                0.9631111224492391,
                0.9657222231229147,
                0.9680000146230062,
                0.9678889115651449,
                0.9695000052452087,
                0.9706111351648966
            ],
            "min": [
                0.9111666679382324,
                0.9398333430290222,
                0.9518333077430725,
                0.9576666951179504,
                0.9588333368301392,
                0.9628333449363708,
                0.9643333554267883,
                0.9660000205039978,
                0.9645000100135803,
                0.9676666855812073
            ],
            "max": [
                0.9259999990463257,
                0.953000009059906,
                0.9583333134651184,
                0.9631666541099548,
                0.9660000205039978,
                0.968666672706604,
                0.972000002861023,
                0.9700000286102295,
                0.9750000238418579,
                0.9725000262260437
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.9253333409627279,
                0.9481666684150696,
                0.9559444586435953,
                0.9617777665456136,
                0.965499997138977,
                0.9680555462837219,
                0.9707222183545431,
                0.9721666773160299,
                0.9710555672645569,
                0.9708888928095499
            ],
            "min": [
                0.9233333468437195,
                0.9445000290870667,
                0.9520000219345093,
                0.9583333134651184,
                0.9620000123977661,
                0.965666651725769,
                0.968999981880188,
                0.9703333377838135,
                0.9703333377838135,
                0.9698333144187927
            ],
            "max": [
                0.9283333420753479,
                0.9518333077430725,
                0.9603333473205566,
                0.9645000100135803,
                0.9674999713897705,
                0.9701666831970215,
                0.9728333353996277,
                0.9733333587646484,
                0.971833348274231,
                0.972000002861023
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.9120000004768372,
                0.9409444332122803,
                0.9495000044504801,
                0.9557222127914429,
                0.9617777864138285,
                0.9646666646003723,
                0.9659444491068522,
                0.967388908068339,
                0.9681110978126526,
                0.9666111071904501
            ],
            "min": [
                0.9103333353996277,
                0.9401666522026062,
                0.9453333616256714,
                0.9509999752044678,
                0.9573333263397217,
                0.9598333239555359,
                0.9614999890327454,
                0.9626666903495789,
                0.9623333215713501,
                0.9605000019073486
            ],
            "max": [
                0.9146666526794434,
                0.9419999718666077,
                0.9518333077430725,
                0.9586666822433472,
                0.9653333425521851,
                0.9696666598320007,
                0.9701666831970215,
                0.9726666808128357,
                0.9738333225250244,
                0.9721666574478149
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.9015000065167745,
                0.9347777764002482,
                0.9472222129503886,
                0.9539999961853027,
                0.9592222372690836,
                0.9614444375038147,
                0.9626110990842184,
                0.9637222290039062,
                0.9649444619814554,
                0.9649444421132406
            ],
            "min": [
                0.9011666774749756,
                0.9306666851043701,
                0.9434999823570251,
                0.9523333311080933,
                0.9578333497047424,
                0.9598333239555359,
                0.9606666564941406,
                0.9605000019073486,
                0.9621666669845581,
                0.9626666903495789
            ],
            "max": [
                0.9020000100135803,
                0.9394999742507935,
                0.949833333492279,
                0.956333339214325,
                0.9613333344459534,
                0.9639999866485596,
                0.965833306312561,
                0.968833327293396,
                0.9691666960716248,
                0.9681666493415833
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.8952222267786661,
                0.9299444556236267,
                0.946055551369985,
                0.9524444540341696,
                0.9578333298365275,
                0.9593888918558756,
                0.9610555768013,
                0.962666650613149,
                0.9628888765970866,
                0.9638333519299825
            ],
            "min": [
                0.8913333415985107,
                0.924833357334137,
                0.9424999952316284,
                0.9491666555404663,
                0.9543333053588867,
                0.956166684627533,
                0.9585000276565552,
                0.9598333239555359,
                0.9605000019073486,
                0.9610000252723694
            ],
            "max": [
                0.9014999866485596,
                0.9346666932106018,
                0.9508333206176758,
                0.9568333625793457,
                0.9635000228881836,
                0.9628333449363708,
                0.9643333554267883,
                0.9648333191871643,
                0.9641666412353516,
                0.9668333530426025
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.9112777709960938,
                0.9400000174840292,
                0.9511111179987589,
                0.9561111132303873,
                0.9609444538752238,
                0.9657777547836304,
                0.9674999912579855,
                0.9694444537162781,
                0.9679444432258606,
                0.9691666563351949
            ],
            "min": [
                0.9046666622161865,
                0.9388333559036255,
                0.9486666917800903,
                0.9514999985694885,
                0.9588333368301392,
                0.9649999737739563,
                0.965833306312561,
                0.9676666855812073,
                0.9651666879653931,
                0.968833327293396
            ],
            "max": [
                0.9181666374206543,
                0.9423333406448364,
                0.9549999833106995,
                0.9595000147819519,
                0.9629999995231628,
                0.9673333168029785,
                0.9698333144187927,
                0.971833348274231,
                0.9696666598320007,
                0.9696666598320007
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.8963333169619242,
                0.9314444462458292,
                0.9473333358764648,
                0.9546111226081848,
                0.9587777853012085,
                0.9606666763623556,
                0.960444450378418,
                0.96061110496521,
                0.9613333145777384,
                0.9616111318270365
            ],
            "min": [
                0.8949999809265137,
                0.9291666746139526,
                0.9455000162124634,
                0.9520000219345093,
                0.956333339214325,
                0.9578333497047424,
                0.9578333497047424,
                0.9574999809265137,
                0.9599999785423279,
                0.9610000252723694
            ],
            "max": [
                0.8974999785423279,
                0.9333333373069763,
                0.949999988079071,
                0.9595000147819519,
                0.9631666541099548,
                0.9645000100135803,
                0.9626666903495789,
                0.9628333449363708,
                0.9624999761581421,
                0.9620000123977661
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.708388884862264,
                0.8240555723508199,
                0.8708333373069763,
                0.8947222232818604,
                0.9085555672645569,
                0.9168888926506042,
                0.9245555400848389,
                0.9302777846654257,
                0.9357222318649292,
                0.9407222270965576
            ],
            "min": [
                0.7013333439826965,
                0.8163333535194397,
                0.8658333420753479,
                0.890666663646698,
                0.9051666855812073,
                0.9110000133514404,
                0.9173333048820496,
                0.9240000247955322,
                0.9313333630561829,
                0.9355000257492065
            ],
            "max": [
                0.7213333249092102,
                0.8351666927337646,
                0.875333309173584,
                0.8971666693687439,
                0.9121666550636292,
                0.9204999804496765,
                0.9286666512489319,
                0.934166669845581,
                0.9384999871253967,
                0.9443333148956299
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.9174999992052714,
                0.9426666498184204,
                0.949999988079071,
                0.9588333169619242,
                0.9624444444974264,
                0.9663333296775818,
                0.9674444397290548,
                0.9677777886390686,
                0.9680555462837219,
                0.9680555462837219
            ],
            "min": [
                0.9169999957084656,
                0.9411666393280029,
                0.9456666707992554,
                0.9566666483879089,
                0.9605000019073486,
                0.9631666541099548,
                0.9651666879653931,
                0.9653333425521851,
                0.965666651725769,
                0.9633333086967468
            ],
            "max": [
                0.9183333516120911,
                0.9436666369438171,
                0.9543333053588867,
                0.9616666436195374,
                0.9646666646003723,
                0.9691666960716248,
                0.968999981880188,
                0.9700000286102295,
                0.9696666598320007,
                0.9713333249092102
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.7029444376627604,
                0.8078333338101705,
                0.8535555601119995,
                0.8771666685740153,
                0.8899999856948853,
                0.899999996026357,
                0.9087222417195638,
                0.9157222112019857,
                0.9227222402890524,
                0.9279999931653341
            ],
            "min": [
                0.6991666555404663,
                0.8029999732971191,
                0.8501666784286499,
                0.8743333220481873,
                0.8883333206176758,
                0.8988333344459534,
                0.906166672706604,
                0.9135000109672546,
                0.9200000166893005,
                0.9243333339691162
            ],
            "max": [
                0.7096666693687439,
                0.8106666803359985,
                0.8568333387374878,
                0.8816666603088379,
                0.8926666378974915,
                0.9016666412353516,
                0.9125000238418579,
                0.918833315372467,
                0.9258333444595337,
                0.9308333396911621
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.9246110916137695,
                0.9484999974568685,
                0.9568888942400614,
                0.9612222115198771,
                0.9633888999621073,
                0.965999980767568,
                0.9674444397290548,
                0.9659444689750671,
                0.9676666657129923,
                0.9686111013094584
            ],
            "min": [
                0.918833315372467,
                0.9426666498184204,
                0.95333331823349,
                0.9571666717529297,
                0.9580000042915344,
                0.9631666541099548,
                0.965499997138977,
                0.9618333578109741,
                0.9651666879653931,
                0.9648333191871643
            ],
            "max": [
                0.9279999732971191,
                0.9556666612625122,
                0.9603333473205566,
                0.9633333086967468,
                0.9668333530426025,
                0.9681666493415833,
                0.9693333506584167,
                0.971666693687439,
                0.9723333120346069,
                0.9728333353996277
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};

const kmnistValLossResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.31770962476730347,
                0.2085175762573878,
                0.17058584094047546,
                0.15156511465708414,
                0.13841448724269867,
                0.13198829193909964,
                0.1318674236536026,
                0.1365026036898295,
                0.1405777633190155,
                0.15330096085866293
            ],
            "min": [
                0.3080422580242157,
                0.20354574918746948,
                0.16061730682849884,
                0.1392444521188736,
                0.13002154231071472,
                0.12955643236637115,
                0.12907737493515015,
                0.12726125121116638,
                0.12729839980602264,
                0.14594510197639465
            ],
            "max": [
                0.32416269183158875,
                0.21802465617656708,
                0.17774000763893127,
                0.15816408395767212,
                0.1445566862821579,
                0.13606929779052734,
                0.13741157948970795,
                0.14759822189807892,
                0.15187080204486847,
                0.16555626690387726
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.2759418586889903,
                0.1889632691939672,
                0.1511606971422831,
                0.13565156857172647,
                0.1258697211742401,
                0.11842926839987437,
                0.11584708094596863,
                0.11499338100353877,
                0.11457830667495728,
                0.11649169276158015
            ],
            "min": [
                0.26629385352134705,
                0.18503263592720032,
                0.14832207560539246,
                0.13295026123523712,
                0.1226276382803917,
                0.11446038633584976,
                0.11131459474563599,
                0.10985632240772247,
                0.10976950824260712,
                0.1129586398601532
            ],
            "max": [
                0.288636714220047,
                0.19667138159275055,
                0.1550610512495041,
                0.13783371448516846,
                0.1300562620162964,
                0.12503184378147125,
                0.12467046827077866,
                0.12519147992134094,
                0.12334060668945312,
                0.12269508093595505
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.36230185627937317,
                0.2379801720380783,
                0.18766345083713531,
                0.15698864062627158,
                0.14085082709789276,
                0.12980266163746515,
                0.12677058577537537,
                0.12360137949387233,
                0.11867141723632812,
                0.11996226757764816
            ],
            "min": [
                0.3524644374847412,
                0.22605761885643005,
                0.1746336817741394,
                0.1450069099664688,
                0.13073454797267914,
                0.12156613171100616,
                0.11861953884363174,
                0.11178549379110336,
                0.10526567697525024,
                0.10232535749673843
            ],
            "max": [
                0.37342652678489685,
                0.24957714974880219,
                0.21031400561332703,
                0.17974820733070374,
                0.15717007219791412,
                0.1453087329864502,
                0.14104419946670532,
                0.13535456359386444,
                0.12880805134773254,
                0.13158303499221802
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.26609544456005096,
                0.17751501500606537,
                0.14443454146385193,
                0.12730703006188074,
                0.11885557572046916,
                0.11546244472265244,
                0.11487387865781784,
                0.11915452529986699,
                0.12555379420518875,
                0.12216924379269282
            ],
            "min": [
                0.23417656123638153,
                0.15155218541622162,
                0.1331535130739212,
                0.11917721480131149,
                0.1088099554181099,
                0.10761512070894241,
                0.10452613234519958,
                0.11009494960308075,
                0.10913421958684921,
                0.11287043243646622
            ],
            "max": [
                0.29422247409820557,
                0.19830812513828278,
                0.1591639518737793,
                0.14059379696846008,
                0.13066376745700836,
                0.12204108387231827,
                0.12180742621421814,
                0.12512943148612976,
                0.14666780829429626,
                0.13556985557079315
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.24470030764738718,
                0.17116866012414297,
                0.1432077536980311,
                0.12515859305858612,
                0.11584135890007019,
                0.11099691440661748,
                0.1086246594786644,
                0.11003582427899043,
                0.11983663340409596,
                0.12850166857242584
            ],
            "min": [
                0.2285057157278061,
                0.15513096749782562,
                0.1273472011089325,
                0.11259432137012482,
                0.10759136825799942,
                0.1080734059214592,
                0.10714961588382721,
                0.1097424104809761,
                0.11942388862371445,
                0.12364314496517181
            ],
            "max": [
                0.2605992555618286,
                0.18254408240318298,
                0.1517576426267624,
                0.13447870314121246,
                0.12475869059562683,
                0.11656919121742249,
                0.11141625791788101,
                0.11060481518507004,
                0.12045326083898544,
                0.13723762333393097
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.2962787051995595,
                0.2047397941350937,
                0.1681735416253408,
                0.14706888794898987,
                0.13291528820991516,
                0.12600723405679068,
                0.12286540617545445,
                0.1235192318757375,
                0.12648422519365946,
                0.14013110101222992
            ],
            "min": [
                0.29348501563072205,
                0.19343361258506775,
                0.1603153944015503,
                0.1382448971271515,
                0.1221369206905365,
                0.11321678757667542,
                0.10955984145402908,
                0.10917291045188904,
                0.10892383754253387,
                0.12062892317771912
            ],
            "max": [
                0.30168822407722473,
                0.21710526943206787,
                0.17990629374980927,
                0.1580350399017334,
                0.14417056739330292,
                0.13657382130622864,
                0.13330477476119995,
                0.1368180811405182,
                0.1417301893234253,
                0.1554926484823227
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.32382123668988544,
                0.21475087106227875,
                0.17137254774570465,
                0.15143053233623505,
                0.13901245097319284,
                0.1339260290066401,
                0.1328432708978653,
                0.1353133718172709,
                0.13862431546052298,
                0.1427102933327357
            ],
            "min": [
                0.31951388716697693,
                0.20878328382968903,
                0.1676008105278015,
                0.14807859063148499,
                0.13690011203289032,
                0.13334685564041138,
                0.1323644369840622,
                0.1321498155593872,
                0.13430698215961456,
                0.13882046937942505
            ],
            "max": [
                0.3301990032196045,
                0.22449305653572083,
                0.17747615277767181,
                0.15391728281974792,
                0.1408897191286087,
                0.13441599905490875,
                0.13359713554382324,
                0.1388198286294937,
                0.1429111361503601,
                0.14939743280410767
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.35100014011065167,
                0.23022277156511942,
                0.1819616506497065,
                0.15864847103754678,
                0.144507164756457,
                0.13600869476795197,
                0.13074045876661936,
                0.12848517298698425,
                0.1262305130561193,
                0.12644036362568536
            ],
            "min": [
                0.3337765634059906,
                0.21460546553134918,
                0.1668279469013214,
                0.1466052383184433,
                0.13514825701713562,
                0.13011808693408966,
                0.12684546411037445,
                0.12123878300189972,
                0.11924507468938828,
                0.1199442446231842
            ],
            "max": [
                0.3619009256362915,
                0.24266408383846283,
                0.19484943151474,
                0.16752667725086212,
                0.1544439047574997,
                0.14500677585601807,
                0.1378869265317917,
                0.13472072780132294,
                0.13529139757156372,
                0.13601218163967133
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.29555410146713257,
                0.19790847599506378,
                0.1577960600455602,
                0.14132323364416757,
                0.1283400555451711,
                0.1175215740998586,
                0.11202241231997807,
                0.1105369006594022,
                0.11509354164203008,
                0.11706741154193878
            ],
            "min": [
                0.27101871371269226,
                0.1925273984670639,
                0.14732111990451813,
                0.1262989044189453,
                0.11853678524494171,
                0.10871455818414688,
                0.10143540799617767,
                0.10205599665641785,
                0.10744418203830719,
                0.11186093837022781
            ],
            "max": [
                0.31114840507507324,
                0.2010888010263443,
                0.16475121676921844,
                0.1581011414527893,
                0.13805095851421356,
                0.12596449255943298,
                0.12041570246219635,
                0.11604335159063339,
                0.11949692666530609,
                0.1263308972120285
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.34766098856925964,
                0.22722977896531424,
                0.1764303743839264,
                0.15090263386567435,
                0.13829301794370016,
                0.13314628352721533,
                0.13162521521250406,
                0.13065755118926367,
                0.12995852530002594,
                0.1304323375225067
            ],
            "min": [
                0.3408949673175812,
                0.21760296821594238,
                0.16611017286777496,
                0.14014436304569244,
                0.12748895585536957,
                0.12193270772695541,
                0.12044849991798401,
                0.12054721266031265,
                0.12283527851104736,
                0.12801657617092133
            ],
            "max": [
                0.35670405626296997,
                0.23460711538791656,
                0.18224619328975677,
                0.15777286887168884,
                0.14442004263401031,
                0.1405286192893982,
                0.14132370054721832,
                0.14060473442077637,
                0.13725344836711884,
                0.13350999355316162
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.9822598695755005,
                0.5930772622426351,
                0.4334272046883901,
                0.35171295205752057,
                0.3029533823331197,
                0.2689935068289439,
                0.24250469108422598,
                0.22095365822315216,
                0.20313933988412222,
                0.18834475179513296
            ],
            "min": [
                0.9313379526138306,
                0.5574749112129211,
                0.4115006625652313,
                0.33910542726516724,
                0.29541653394699097,
                0.2615472674369812,
                0.23386956751346588,
                0.21179598569869995,
                0.1939927637577057,
                0.17941200733184814
            ],
            "max": [
                1.0091458559036255,
                0.6117382645606995,
                0.4532877504825592,
                0.3688744008541107,
                0.3163558542728424,
                0.2809145152568817,
                0.2542121708393097,
                0.23288469016551971,
                0.21508938074111938,
                0.19995686411857605
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.2755924165248871,
                0.1876809000968933,
                0.15949325760205588,
                0.13495981444915137,
                0.12097357461849849,
                0.11421189953883489,
                0.11165000995000203,
                0.11059226592381795,
                0.1129743680357933,
                0.11868597318728764
            ],
            "min": [
                0.2687525451183319,
                0.1776680052280426,
                0.14175105094909668,
                0.12090659886598587,
                0.10970087349414825,
                0.10837627947330475,
                0.10797233879566193,
                0.10697435587644577,
                0.10723498463630676,
                0.10548589378595352
            ],
            "max": [
                0.2790552079677582,
                0.19280654191970825,
                0.16951192915439606,
                0.14395783841609955,
                0.12940585613250732,
                0.12178702652454376,
                0.11649281531572342,
                0.11544813215732574,
                0.12206525355577469,
                0.13439737260341644
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.9897043108940125,
                0.6384400129318237,
                0.49375609556833905,
                0.41470685601234436,
                0.363703191280365,
                0.3262884020805359,
                0.2966509759426117,
                0.2721632818380992,
                0.2515895913044612,
                0.2341844985882441
            ],
            "min": [
                0.9619143009185791,
                0.6269916296005249,
                0.4837433695793152,
                0.4010847210884094,
                0.3492874801158905,
                0.3120919466018677,
                0.2830521762371063,
                0.2594391405582428,
                0.23995967209339142,
                0.2237670123577118
            ],
            "max": [
                1.0077049732208252,
                0.6517139673233032,
                0.50259929895401,
                0.4230623245239258,
                0.3723626732826233,
                0.33585572242736816,
                0.30740058422088623,
                0.2839909791946411,
                0.2640792429447174,
                0.24700620770454407
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.24742061893145242,
                0.166051983833313,
                0.1391909917195638,
                0.12462160736322403,
                0.11924800525108974,
                0.11608800788720448,
                0.11795693884293239,
                0.1289204110701879,
                0.13258601476748785,
                0.13338409860928854
            ],
            "min": [
                0.23062311112880707,
                0.14563120901584625,
                0.12510794401168823,
                0.11382701247930527,
                0.10979194939136505,
                0.11407267302274704,
                0.11186890304088593,
                0.1166071742773056,
                0.12016452103853226,
                0.12549234926700592
            ],
            "max": [
                0.26593464612960815,
                0.17992311716079712,
                0.15003883838653564,
                0.1372196525335312,
                0.13016270101070404,
                0.11996880918741226,
                0.12676876783370972,
                0.1425301432609558,
                0.1464959681034088,
                0.14779150485992432
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};


const kmnistTestResults = {
    "labels": [
        "Average Pooling + ELU",
        "Average Pooling + GELU",
        "Average Pooling + Leaky ReLU",
        "Average Pooling + ReLU",
        "Average Pooling + Logistic",
        "Average Pooling + Swish",
        "Average Pooling + Tanh",
        "Max Pooling + ELU",
        "Max Pooling + GELU",
        "Max Pooling + Leaky ReLU",
        "Max Pooling + ReLU",
        "Max Pooling + Logistic",
        "Max Pooling + Swish",
        "Max Pooling + Tanh"
    ],
    "datasets": [
        {
            "label": "Test Accuracy",
            "data": [
                0.922000010808309,
                0.9233333269755045,
                0.9177999893824259,
                0.920633335908254,
                0.8408000071843466,
                0.9212666749954224,
                0.9084666768709818,
                0.9290333191553751,
                0.9238333304723104,
                0.9252333442370096,
                0.9249666730562845,
                0.8652333418528239,
                0.9299333294232687,
                0.9216333429018656
            ],
            "min": [
                0.9175000190734863,
                0.9172999858856201,
                0.9089999794960022,
                0.9126999974250793,
                0.8335000276565552,
                0.9168000221252441,
                0.9038000106811523,
                0.9280999898910522,
                0.9211000204086304,
                0.9241999983787537,
                0.923799991607666,
                0.8622000217437744,
                0.9293000102043152,
                0.919700026512146
            ],
            "max": [
                0.925599992275238,
                0.9337999820709229,
                0.9269999861717224,
                0.9315000176429749,
                0.847100019454956,
                0.9251999855041504,
                0.9135000109672546,
                0.9294999837875366,
                0.9262999892234802,
                0.926800012588501,
                0.9271000027656555,
                0.8671000003814697,
                0.9307000041007996,
                0.9233999848365784
            ]
        }
    ]
};



const emnistValAccuracyResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.7710401813189188,
                0.8174349864323934,
                0.8327127893765768,
                0.8424645264943441,
                0.8488179643948873,
                0.8532506028811137,
                0.8545212745666504,
                0.8552600344022115,
                0.8561761379241943,
                0.8564716378847758
            ],
            "min": [
                0.7617907524108887,
                0.8132092356681824,
                0.8292553424835205,
                0.8384751677513123,
                0.8460106253623962,
                0.852393627166748,
                0.8539007306098938,
                0.8534574508666992,
                0.8546985983848572,
                0.8534574508666992
            ],
            "max": [
                0.7798758745193481,
                0.8223404288291931,
                0.8365248441696167,
                0.8452127575874329,
                0.8504432439804077,
                0.8542553186416626,
                0.8555850982666016,
                0.8569148778915405,
                0.8583333492279053,
                0.8595744967460632
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.7840721209843954,
                0.819119393825531,
                0.8361997604370117,
                0.8442080418268839,
                0.8505910038948059,
                0.8544326225916544,
                0.8567966818809509,
                0.8583628932634989,
                0.8599881728490194,
                0.861672580242157
            ],
            "min": [
                0.7813829779624939,
                0.8152482509613037,
                0.8326241374015808,
                0.8417553305625916,
                0.8484042286872864,
                0.8509751558303833,
                0.8532801270484924,
                0.8552305102348328,
                0.8565602898597717,
                0.8597517609596252
            ],
            "max": [
                0.7869681119918823,
                0.8254432678222656,
                0.8418439626693726,
                0.8477836847305298,
                0.853723406791687,
                0.8572695255279541,
                0.8592198491096497,
                0.8617907762527466,
                0.8639184236526489,
                0.8643617033958435
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.8100472887357076,
                0.8385342756907145,
                0.8495862682660421,
                0.8573581576347351,
                0.8605792125066122,
                0.8639480074246725,
                0.8649527231852213,
                0.8658392429351807,
                0.8668439785639445,
                0.8666075666745504
            ],
            "min": [
                0.8073581457138062,
                0.8352836966514587,
                0.8453013896942139,
                0.8527482151985168,
                0.8564716577529907,
                0.8583333492279053,
                0.8593971729278564,
                0.8614361882209778,
                0.8632092475891113,
                0.8622340559959412
            ],
            "max": [
                0.8114361763000488,
                0.841312050819397,
                0.8520389795303345,
                0.8620567321777344,
                0.8645390272140503,
                0.8684397339820862,
                0.8700354695320129,
                0.8714538812637329,
                0.8715425729751587,
                0.8712766170501709
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.7869385282198588,
                0.8202127814292908,
                0.8355496327082316,
                0.8458037773768107,
                0.8518321315447489,
                0.8558215101559957,
                0.8593380649884542,
                0.8611406683921814,
                0.8627068599065145,
                0.8635342717170715
            ],
            "min": [
                0.7842198610305786,
                0.8188830018043518,
                0.8342198729515076,
                0.8445035219192505,
                0.8507091999053955,
                0.8542553186416626,
                0.8582446575164795,
                0.8604609966278076,
                0.8617021441459656,
                0.862677276134491
            ],
            "max": [
                0.7883865237236023,
                0.8211879730224609,
                0.8380318880081177,
                0.8465425372123718,
                0.853812038898468,
                0.8578900694847107,
                0.8601950407028198,
                0.8620567321777344,
                0.8632978796958923,
                0.8644503355026245
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.7689125339190165,
                0.8117316961288452,
                0.8309101661046346,
                0.8405142029126486,
                0.846276581287384,
                0.8517139355341593,
                0.8542553186416626,
                0.8572399616241455,
                0.8585992852846781,
                0.8604609767595927
            ],
            "min": [
                0.7663120627403259,
                0.8080673813819885,
                0.8282801508903503,
                0.8389184474945068,
                0.8431737422943115,
                0.8485815525054932,
                0.8507091999053955,
                0.853723406791687,
                0.8548758625984192,
                0.8578900694847107
            ],
            "max": [
                0.7719858288764954,
                0.8147163391113281,
                0.8328900933265686,
                0.8424645662307739,
                0.8504432439804077,
                0.8554077744483948,
                0.8570035696029663,
                0.8603723645210266,
                0.8605496287345886,
                0.8624113202095032
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.799172560373942,
                0.8318853378295898,
                0.8466607530911764,
                0.8537529508272806,
                0.8587470451990763,
                0.861583928267161,
                0.8640070954958597,
                0.8650709390640259,
                0.8646572033564249,
                0.8640366593996683
            ],
            "min": [
                0.797517716884613,
                0.827482283115387,
                0.8436170220375061,
                0.8499113321304321,
                0.8567376136779785,
                0.860017716884613,
                0.8628545999526978,
                0.8640071153640747,
                0.8631205558776855,
                0.8629432916641235
            ],
            "max": [
                0.8022162914276123,
                0.8348404169082642,
                0.8518617153167725,
                0.8584219813346863,
                0.8620567321777344,
                0.8642730712890625,
                0.8650709390640259,
                0.866134762763977,
                0.8664893507957458,
                0.8654255270957947
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.7999704678853353,
                0.8304373423258463,
                0.8446808457374573,
                0.8542848825454712,
                0.8593085209528605,
                0.8629137078921,
                0.8654550909996033,
                0.8663711547851562,
                0.8661051988601685,
                0.8661347428957621
            ],
            "min": [
                0.7970744967460632,
                0.8268616795539856,
                0.8409574627876282,
                0.8529255390167236,
                0.8580673933029175,
                0.8618794083595276,
                0.8646276593208313,
                0.8648936152458191,
                0.8657801151275635,
                0.8654255270957947
            ],
            "max": [
                0.8020390272140503,
                0.8332446813583374,
                0.8477836847305298,
                0.8564716577529907,
                0.8606383204460144,
                0.8640071153640747,
                0.866134762763977,
                0.8679964542388916,
                0.8664007186889648,
                0.867464542388916
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.7842494050661722,
                0.8235520323117574,
                0.8389184276262919,
                0.8485520084698995,
                0.8546099265416464,
                0.8582151333491007,
                0.860342780749003,
                0.8617316881815592,
                0.8641548554102579,
                0.8647754192352295
            ],
            "min": [
                0.7789893746376038,
                0.8188830018043518,
                0.8353723287582397,
                0.8459219932556152,
                0.8526595830917358,
                0.8562943339347839,
                0.8581560254096985,
                0.8603723645210266,
                0.8632092475891113,
                0.8642730712890625
            ],
            "max": [
                0.7933510541915894,
                0.8297872543334961,
                0.8423758745193481,
                0.8499113321304321,
                0.8582446575164795,
                0.8619681000709534,
                0.8640957474708557,
                0.8639184236526489,
                0.8648049831390381,
                0.8657801151275635
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.7694740096728007,
                0.8096631169319153,
                0.8276891112327576,
                0.8377954959869385,
                0.8441489537556967,
                0.8504137198130289,
                0.8526595830917358,
                0.8559692700703939,
                0.8572695056597391,
                0.8588948051134745
            ],
            "min": [
                0.7647163271903992,
                0.8070035576820374,
                0.8270390033721924,
                0.8348404169082642,
                0.8421986103057861,
                0.8477836847305298,
                0.8498227000236511,
                0.8522163033485413,
                0.8534574508666992,
                0.8533688187599182
            ],
            "max": [
                0.7726950645446777,
                0.8123226761817932,
                0.8289006948471069,
                0.8410460948944092,
                0.8469858169555664,
                0.8541666865348816,
                0.8570035696029663,
                0.8623226881027222,
                0.8643617033958435,
                0.8669326305389404
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.8080969254175822,
                0.8351654807726542,
                0.8467494249343872,
                0.8532506028811137,
                0.8561465938886007,
                0.8586583733558655,
                0.8599586089452108,
                0.8610224723815918,
                0.8601359327634176,
                0.8585993051528931
            ],
            "min": [
                0.8054078221321106,
                0.8304077982902527,
                0.8453900814056396,
                0.8521276712417603,
                0.8552305102348328,
                0.8581560254096985,
                0.8585106134414673,
                0.8593971729278564,
                0.8582446575164795,
                0.8564716577529907
            ],
            "max": [
                0.8099290728569031,
                0.8395389914512634,
                0.8494681119918823,
                0.8542553186416626,
                0.8570035696029663,
                0.8590425252914429,
                0.8608155846595764,
                0.8634752035140991,
                0.86258864402771,
                0.861258864402771
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.7856678565343221,
                0.8223699529965719,
                0.8381205598513285,
                0.847517728805542,
                0.8530732790629069,
                0.8566784858703613,
                0.860342800617218,
                0.8624113400777181,
                0.8624408841133118,
                0.8623818159103394
            ],
            "min": [
                0.7804964780807495,
                0.8117907643318176,
                0.8307623863220215,
                0.8406915068626404,
                0.8483155965805054,
                0.8520389795303345,
                0.8573581576347351,
                0.8591312170028687,
                0.8579787015914917,
                0.8583333492279053
            ],
            "max": [
                0.7959219813346863,
                0.8312942981719971,
                0.8426418304443359,
                0.8527482151985168,
                0.8587765693664551,
                0.8620567321777344,
                0.8640071153640747,
                0.8656914830207825,
                0.8656914830207825,
                0.8656028509140015
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Logistic",
            "data": [
                0.5594267050425211,
                0.7171690265337626,
                0.7667553226153055,
                0.7910165588061014,
                0.8067375818888346,
                0.8168144027392069,
                0.8245862722396851,
                0.8301713864008585,
                0.8348699808120728,
                0.8393025994300842
            ],
            "min": [
                0.5313829779624939,
                0.7052304744720459,
                0.7595744729042053,
                0.7875886559486389,
                0.8047872185707092,
                0.8140957355499268,
                0.8218971490859985,
                0.8255318999290466,
                0.8304077982902527,
                0.8358156085014343
            ],
            "max": [
                0.5923758745193481,
                0.7338652610778809,
                0.7756205797195435,
                0.7953014373779297,
                0.8095744848251343,
                0.8195921778678894,
                0.827570915222168,
                0.833776593208313,
                0.8390070796012878,
                0.8425531983375549
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.7885638276735941,
                0.8242907722791036,
                0.8396867513656616,
                0.8498818079630533,
                0.8534278869628906,
                0.8580378293991089,
                0.8592198491096497,
                0.8595744570096334,
                0.8615543643633524,
                0.86258864402771
            ],
            "min": [
                0.7853723168373108,
                0.8226950168609619,
                0.8387411236763,
                0.8466312289237976,
                0.8502659797668457,
                0.8564716577529907,
                0.8585993051528931,
                0.8579787015914917,
                0.8597517609596252,
                0.861347496509552
            ],
            "max": [
                0.7937943339347839,
                0.8260638117790222,
                0.8405141830444336,
                0.8516843914985657,
                0.8554077744483948,
                0.8593084812164307,
                0.8602836728096008,
                0.8607269525527954,
                0.86258864402771,
                0.8641843795776367
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                0.49893616636594135,
                0.6679077943166097,
                0.734515368938446,
                0.7669917345046997,
                0.7848404049873352,
                0.7992021242777506,
                0.8078309694925944,
                0.8156619270642599,
                0.8221926689147949,
                0.8275118271509806
            ],
            "min": [
                0.4870567321777344,
                0.6595744490623474,
                0.7283688187599182,
                0.7629432678222656,
                0.7804077863693237,
                0.7952127456665039,
                0.8045212626457214,
                0.8123226761817932,
                0.8194149136543274,
                0.8246454000473022
            ],
            "max": [
                0.522606372833252,
                0.679964542388916,
                0.7466312050819397,
                0.7733156085014343,
                0.7921099066734314,
                0.8059397339820862,
                0.8129432797431946,
                0.8209219574928284,
                0.827659547328949,
                0.8322694897651672
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};



const emnistValLossResults = {
    "labels": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10
    ],
    "datasets": [
        {
            "label": "Average Pooling + Tanh",
            "data": [
                0.7476716836293539,
                0.5587495366732279,
                0.5002851585547129,
                0.46795422832171124,
                0.4483143786589305,
                0.43602339426676434,
                0.4281856218973796,
                0.42341257135073346,
                0.4208594759305318,
                0.4198661645253499
            ],
            "min": [
                0.7093890905380249,
                0.5366384387016296,
                0.4883228838443756,
                0.46045035123825073,
                0.4425397217273712,
                0.43070492148399353,
                0.4231855571269989,
                0.41858869791030884,
                0.41567277908325195,
                0.414013534784317
            ],
            "max": [
                0.7763840556144714,
                0.5766626000404358,
                0.509819746017456,
                0.4732673466205597,
                0.4526236951351166,
                0.4406633973121643,
                0.43333739042282104,
                0.428786039352417,
                0.4260824918746948,
                0.42458444833755493
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ReLU",
            "data": [
                0.6681119799613953,
                0.542975127696991,
                0.4848802387714386,
                0.45519279440244037,
                0.43662595748901367,
                0.4249812165896098,
                0.4163151780764262,
                0.41167962551116943,
                0.40822457273801166,
                0.40295108159383136
            ],
            "min": [
                0.6616153120994568,
                0.5238566994667053,
                0.464911550283432,
                0.4413738250732422,
                0.42631930112838745,
                0.4182494282722473,
                0.4123975336551666,
                0.4069637954235077,
                0.40256398916244507,
                0.39820370078086853
            ],
            "max": [
                0.6761227250099182,
                0.5549808740615845,
                0.49630632996559143,
                0.4623088538646698,
                0.4423252046108246,
                0.4311754107475281,
                0.4237860143184662,
                0.41786181926727295,
                0.4128725230693817,
                0.40689587593078613
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + ELU",
            "data": [
                0.5795406500498453,
                0.47765899697939557,
                0.4352071483929952,
                0.4136932889620463,
                0.40218831102053326,
                0.39578091104825336,
                0.39268311858177185,
                0.3923969566822052,
                0.3945443133513133,
                0.3982478678226471
            ],
            "min": [
                0.5759708881378174,
                0.46867257356643677,
                0.42923325300216675,
                0.4069918692111969,
                0.3942278027534485,
                0.38678696751594543,
                0.38347309827804565,
                0.38275986909866333,
                0.38338321447372437,
                0.38467228412628174
            ],
            "max": [
                0.585555911064148,
                0.48545193672180176,
                0.44520437717437744,
                0.4242081046104431,
                0.41225695610046387,
                0.4052787721157074,
                0.4012767970561981,
                0.398887038230896,
                0.40040504932403564,
                0.4064273536205292
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ELU",
            "data": [
                0.6668765942255656,
                0.5370448629061381,
                0.4817464351654053,
                0.44894762833913165,
                0.4290379186471303,
                0.41488386193911236,
                0.40535446008046466,
                0.3993663291136424,
                0.39608366290728253,
                0.39483680327733356
            ],
            "min": [
                0.6645161509513855,
                0.5311673879623413,
                0.4765283763408661,
                0.44698473811149597,
                0.42769837379455566,
                0.41262298822402954,
                0.4008513391017914,
                0.39431264996528625,
                0.39112427830696106,
                0.3882022798061371
            ],
            "max": [
                0.6711791753768921,
                0.540189266204834,
                0.4852488934993744,
                0.4512796103954315,
                0.4299955666065216,
                0.41790324449539185,
                0.41108718514442444,
                0.40747109055519104,
                0.40582966804504395,
                0.4058298170566559
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Leaky ReLU",
            "data": [
                0.7329772313435873,
                0.5753913521766663,
                0.5077662567297617,
                0.47037718693415326,
                0.44739410281181335,
                0.43177570899327594,
                0.42258721590042114,
                0.4142760932445526,
                0.40751172105471295,
                0.4051648477713267
            ],
            "min": [
                0.7249573469161987,
                0.5671997666358948,
                0.49766793847084045,
                0.46116745471954346,
                0.4375596046447754,
                0.4248405396938324,
                0.41848212480545044,
                0.41057440638542175,
                0.4032539427280426,
                0.40191468596458435
            ],
            "max": [
                0.740414559841156,
                0.5868132710456848,
                0.5174257755279541,
                0.4794923663139343,
                0.4556346833705902,
                0.43836456537246704,
                0.42891931533813477,
                0.4215749204158783,
                0.4137839376926422,
                0.40996384620666504
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Swish",
            "data": [
                0.61671382188797,
                0.49517988165219623,
                0.4487685759862264,
                0.42258485158284503,
                0.4070628484090169,
                0.3983204861481984,
                0.3939237097899119,
                0.3929396867752075,
                0.39519867300987244,
                0.399894118309021
            ],
            "min": [
                0.6059600114822388,
                0.483659029006958,
                0.4349212050437927,
                0.4119223356246948,
                0.3989897668361664,
                0.3917127251625061,
                0.3890244960784912,
                0.3885136544704437,
                0.38887524604797363,
                0.39093852043151855
            ],
            "max": [
                0.6227324604988098,
                0.5074962973594666,
                0.4604399502277374,
                0.4302413761615753,
                0.4125913679599762,
                0.40501976013183594,
                0.39980000257492065,
                0.3975304067134857,
                0.3986424207687378,
                0.4077736735343933
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + GELU",
            "data": [
                0.6161542137463888,
                0.5002384682496389,
                0.44942739605903625,
                0.4220469693342845,
                0.404283473889033,
                0.393887460231781,
                0.38838950792948407,
                0.3862636884053548,
                0.3861495554447174,
                0.38825681805610657
            ],
            "min": [
                0.6057127118110657,
                0.49385178089141846,
                0.4384753108024597,
                0.4095577597618103,
                0.3925125300884247,
                0.3824753761291504,
                0.3771572709083557,
                0.375794380903244,
                0.37721332907676697,
                0.3813313841819763
            ],
            "max": [
                0.6232550144195557,
                0.5118298530578613,
                0.46206122636795044,
                0.43203458189964294,
                0.41073188185691833,
                0.3997897505760193,
                0.3944331109523773,
                0.392823725938797,
                0.3927014172077179,
                0.39493948221206665
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Swish",
            "data": [
                0.6706173618634542,
                0.5339386264483134,
                0.47588767608006793,
                0.4411737124125163,
                0.4196618398030599,
                0.4067969222863515,
                0.39951035380363464,
                0.3948957125345866,
                0.39196838935216266,
                0.39063108960787457
            ],
            "min": [
                0.647092878818512,
                0.5128639936447144,
                0.4653380513191223,
                0.4389825463294983,
                0.4155539572238922,
                0.4011346995830536,
                0.39323440194129944,
                0.38892197608947754,
                0.386922150850296,
                0.38556474447250366
            ],
            "max": [
                0.6863347291946411,
                0.5445022583007812,
                0.4816317856311798,
                0.4449675977230072,
                0.4229298233985901,
                0.4115894138813019,
                0.406525582075119,
                0.4031966030597687,
                0.40074634552001953,
                0.3999345600605011
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + ReLU",
            "data": [
                0.7225466767946879,
                0.5771538813908895,
                0.5117669502894083,
                0.4744213918844859,
                0.44901324311892193,
                0.4311569730440776,
                0.42141249775886536,
                0.41367271542549133,
                0.4081918994585673,
                0.4034530719121297
            ],
            "min": [
                0.7079434394836426,
                0.5768312215805054,
                0.5036129355430603,
                0.46522077918052673,
                0.4433879852294922,
                0.42452868819236755,
                0.4128066897392273,
                0.4005316495895386,
                0.39605799317359924,
                0.38981032371520996
            ],
            "max": [
                0.7420811057090759,
                0.5777597427368164,
                0.5159648656845093,
                0.4847494065761566,
                0.45679008960723877,
                0.4367724657058716,
                0.42585721611976624,
                0.42199426889419556,
                0.41708290576934814,
                0.4165167510509491
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Tanh",
            "data": [
                0.6056870023409525,
                0.4959588249524434,
                0.4527336061000824,
                0.4277874330679576,
                0.41424399614334106,
                0.4072910745938619,
                0.40393974383672077,
                0.40361641844113666,
                0.4060107072194417,
                0.41026368737220764
            ],
            "min": [
                0.6017151474952698,
                0.4818008244037628,
                0.438003271818161,
                0.41750121116638184,
                0.40711674094200134,
                0.4028652310371399,
                0.4020111858844757,
                0.40259647369384766,
                0.40214094519615173,
                0.4043940603733063
            ],
            "max": [
                0.6125710606575012,
                0.5076401829719543,
                0.4643484652042389,
                0.4376415014266968,
                0.42242103815078735,
                0.4129427373409271,
                0.40625739097595215,
                0.4045756161212921,
                0.4089263379573822,
                0.4152297377586365
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + GELU",
            "data": [
                0.6676225264867147,
                0.5315680702527364,
                0.4755526880423228,
                0.44276289145151776,
                0.4222388068834941,
                0.40932626525561017,
                0.4011265238126119,
                0.3969927430152893,
                0.3958301742871602,
                0.39639848470687866
            ],
            "min": [
                0.6376245617866516,
                0.5070338249206543,
                0.46331244707107544,
                0.42661842703819275,
                0.4036945402622223,
                0.3916100561618805,
                0.3848573565483093,
                0.38172662258148193,
                0.38117748498916626,
                0.3823433518409729
            ],
            "max": [
                0.6872790455818176,
                0.5575053095817566,
                0.49680617451667786,
                0.4595588445663452,
                0.4354017376899719,
                0.420678973197937,
                0.41241493821144104,
                0.40967845916748047,
                0.4103311002254486,
                0.4122505486011505
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Logistic",
            "data": [
                1.6563671429951985,
                0.9556219379107157,
                0.7567149599393209,
                0.6605125466982523,
                0.6022631327311198,
                0.5628175536791483,
                0.5340027610460917,
                0.5119086702664694,
                0.49432481328646344,
                0.4799530704816182
            ],
            "min": [
                1.5347954034805298,
                0.9008360505104065,
                0.7264111638069153,
                0.6414248943328857,
                0.588183581829071,
                0.5506699085235596,
                0.5226736068725586,
                0.5011134743690491,
                0.4839874505996704,
                0.47014015913009644
            ],
            "max": [
                1.7460284233093262,
                1.0139323472976685,
                0.7909379601478577,
                0.6855422258377075,
                0.6230316162109375,
                0.5816255211830139,
                0.5516693592071533,
                0.5287139415740967,
                0.5103968381881714,
                0.495448499917984
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Max Pooling + Leaky ReLU",
            "data": [
                0.6527308225631714,
                0.5230516195297241,
                0.4675831099351247,
                0.4376531740029653,
                0.4232577880223592,
                0.4142019947369893,
                0.4087909658749898,
                0.404361496369044,
                0.402151495218277,
                0.39819321036338806
            ],
            "min": [
                0.6355533003807068,
                0.5183775424957275,
                0.4620759189128876,
                0.42804569005966187,
                0.4120304584503174,
                0.40445491671562195,
                0.39819443225860596,
                0.3942010998725891,
                0.39413174986839294,
                0.38960593938827515
            ],
            "max": [
                0.6682451367378235,
                0.5278520584106445,
                0.4714243412017822,
                0.44680967926979065,
                0.4303297996520996,
                0.41952788829803467,
                0.41811662912368774,
                0.41208726167678833,
                0.4074952006340027,
                0.4057147204875946
            ],
            "fill": false,
            "tension": 0.2
        },
        {
            "label": "Average Pooling + Logistic",
            "data": [
                1.8634367783864338,
                1.1530152956644695,
                0.8887448906898499,
                0.7567180792490641,
                0.6790739099184672,
                0.62699822584788,
                0.5888492067654928,
                0.5595053831736246,
                0.536250650882721,
                0.517350991566976
            ],
            "min": [
                1.7716084718704224,
                1.1076877117156982,
                0.8528297543525696,
                0.7282391786575317,
                0.6554766893386841,
                0.6063705682754517,
                0.570227324962616,
                0.5425411462783813,
                0.5207427144050598,
                0.5030325651168823
            ],
            "max": [
                1.9249271154403687,
                1.1790657043457031,
                0.9074306488037109,
                0.7736805081367493,
                0.6929546594619751,
                0.6380614638328552,
                0.6020809412002563,
                0.5744491815567017,
                0.5523127317428589,
                0.5342074632644653
            ],
            "fill": false,
            "tension": 0.2
        }
    ]
};


const emnistTestResults = {
    "labels": [
        "Average Pooling + ELU",
        "Average Pooling + GELU",
        "Average Pooling + Leaky ReLU",
        "Average Pooling + ReLU",
        "Average Pooling + Logistic",
        "Average Pooling + Swish",
        "Average Pooling + Tanh",
        "Max Pooling + ELU",
        "Max Pooling + GELU",
        "Max Pooling + Leaky ReLU",
        "Max Pooling + ReLU",
        "Max Pooling + Logistic",
        "Max Pooling + Swish",
        "Max Pooling + Tanh"
    ],
    "datasets": [
        {
            "label": "Test Accuracy",
            "data": [
                0.8609574437141418,
                0.8625709215799967,
                0.8569326400756836,
                0.8559397061665853,
                0.8235106269518534,
                0.8639716108640035,
                0.8549113472302755,
                0.8625886638959249,
                0.8637765844662985,
                0.8625709215799967,
                0.858492890993754,
                0.8346453905105591,
                0.8639893531799316,
                0.8552836775779724
            ],
            "min": [
                0.859255313873291,
                0.8608510494232178,
                0.8561702370643616,
                0.8517553210258484,
                0.818031907081604,
                0.8624467849731445,
                0.8534574508666992,
                0.858404278755188,
                0.8627127408981323,
                0.8596808314323425,
                0.8568084836006165,
                0.829574465751648,
                0.862500011920929,
                0.8520744442939758
            ],
            "max": [
                0.8621276617050171,
                0.8648404479026794,
                0.8575000166893005,
                0.8612233996391296,
                0.8281382918357849,
                0.8655850887298584,
                0.8556914925575256,
                0.8671276569366455,
                0.864787220954895,
                0.8643085360527039,
                0.8607446551322937,
                0.8381382822990417,
                0.8659574389457703,
                0.8583510518074036
            ]
        }
    ]
};






const results = {
    mnist: {
        valAccuracy: mnistValAccuracyResults,
        valLoss: mnistValLossResults,
        test: mnistTestResults
    },
    fashionMnist: {
    	valAccuracy: fashionValAccuracyResults,
        valLoss: fashionValLossResults,    	    	
        test: fashionTestResults
    },
    kMnist: {    	
    	valAccuracy: kmnistValAccuracyResults,
        valLoss: kmnistValLossResults,    	    	
        test: kmnistTestResults
   },
   eMnist: {
    valAccuracy: emnistValAccuracyResults,
    valLoss: emnistValLossResults,    	    	
    test: emnistTestResults
   }
};





function createValidationChart(dataset, results, metric) {

    const metricTitles = {
        accuracy: "Validation Accuracy",
        loss: "Validation Loss"
    };

    const metricTitle = metricTitles[metric];

    if (!metricTitle) {
        throw new Error(`Unsupported validation metric: ${metric}`);
    }

    const canvasId = `${dataset}Val${metric}Chart`;
    const controlsId = `${dataset}Val${metric}Controls`;

    const activations = [...new Set(
        results.datasets.map(d => d.label.split(" + ")[1])
    )].sort();

    const colors = [
        "#36A2EB", "#FF6384", "#4BC0C0",
        "#FF9F40", "#9966FF", "#FFCD56", "#A3C94D"
    ];

    const datasets = [];

    results.datasets.forEach(d => {
        const [pooling, activation] = d.label.split(" + ");
        const color = colors[activations.indexOf(activation)];

        // Minimum boundary
        datasets.push({
            label: `${d.label} Min`,
            data: d.min,
            borderColor: "transparent",
            backgroundColor: "transparent",
            pointRadius: 0,
            pointHoverRadius: 0,
            tension: 0,
            fill: false
        });

        // Maximum boundary and shaded range
        datasets.push({
            label: `${d.label} Range`,
            data: d.max,
            borderColor: "transparent",
            backgroundColor: color + "20",
            pointRadius: 0,
            pointHoverRadius: 0,
            tension: 0,
            fill: "-1"
        });

        // Mean
        datasets.push({
            ...d,
            borderColor: color,
            backgroundColor: color,
            borderDash: pooling === "Average Pooling" ? [6, 4] : [],
            borderWidth: 2,
            pointRadius: 0,
            pointHoverRadius: 5,
            fill: false,
            tension: 0
        });
    });

    const chart = new Chart(document.getElementById(canvasId), {
        type: "line",
        data: {
            labels: results.labels,
            datasets
        },
        options: {
            plugins: {
                title: {
                    display: true,
                    text: `${metricTitle} on ${dataset}`
                },
                legend: {

            		display: () => window.innerWidth > 768,

                    labels: {
                        filter: item => item.datasetIndex % 3 === 2
                    },
                    onClick: (event, item) => {
                        const index = item.datasetIndex;

                        setVisibility(
                            index,
                            !chart.isDatasetVisible(index)
                        );

                        updateButtons();
                        chart.update();
                    }
                },
                tooltip: {
                    filter: item => item.datasetIndex % 3 === 2,
                    callbacks: {
                        afterLabel: context => {
                            const d = context.dataset;
                            const i = context.dataIndex;

                            return [
                                `Min: ${d.min[i].toFixed(4)}`,
                                `Max: ${d.max[i].toFixed(4)}`
                            ];
                        }
                    }
                }
            },
            scales: {
                x: {
                    title: {
                        display: true,
                        text: "Epochs"
                    }
                },
                y: {
                    title: {
                        display: true,
                        text: metricTitle
                    }
                }
            }
        }
    });

    const controls = document.getElementById(controlsId);

    function setVisibility(index, visible) {
        const start = Math.floor(index / 3) * 3;

        for (let i = start; i < start + 3; i++) {
            chart.setDatasetVisibility(i, visible);
        }
    }

    function getIndices(filter) {
        return chart.data.datasets
            .map((d, i) =>
                i % 3 === 2 && filter(d) ? i : -1
            )
            .filter(i => i !== -1);
    }

    function addButton(label, filter, color = "#64748b") {
        const button = document.createElement("button");

        button.textContent = label;
        button.type = "button";
        button.style.backgroundColor = color;
        button.style.color = "#fff";
        button.style.margin = "4px";
        button.style.padding = "8px 14px";
        button.style.border = "none";
        button.style.borderRadius = "5px";
        button.style.cursor = "pointer";

        button.onclick = () => {
            const indices = getIndices(filter);

            const visible = indices.every(i =>
                chart.isDatasetVisible(i)
            );

            indices.forEach(i =>
                setVisibility(i, !visible)
            );

            updateButtons();
            chart.update();
        };

        controls.appendChild(button);

        return { button, filter };
    }

    const buttons = [];

    buttons.push(addButton(
        "Avg Pooling",
        d => d.label.startsWith("Average Pooling")
    ));

    buttons.push(addButton(
        "Max Pooling",
        d => d.label.startsWith("Max Pooling")
    ));

    activations.forEach((activation, i) => {
        buttons.push(addButton(
            activation,
            d => d.label.endsWith(" + " + activation),
            colors[i]
        ));
    });

    function updateButtons() {
        buttons.forEach(({ button, filter }) => {
            const indices = getIndices(filter);

            button.style.opacity = indices.every(i =>
                chart.isDatasetVisible(i)
            ) ? "1" : "0.4";
        });
    }

    const showAll = document.createElement("button");
    showAll.textContent = "Show All";
    showAll.type = "button";

    showAll.onclick = () => {
        chart.data.datasets.forEach((d, i) =>
            chart.setDatasetVisibility(i, true)
        );

        updateButtons();
        chart.update();
    };

    controls.appendChild(showAll);

    updateButtons();

    return chart;
}



function createTestChart(dataset, results) {

	
    const activations = [...new Set(
        results.labels.map(label => label.split(" + ")[1])
    )].sort();
	    
    
    const source = results.datasets[0];

const datasets = ["Average Pooling", "Max Pooling"].map((pooling, i) => ({
    label: pooling,

    data: activations.map(activation => {
        const index = results.labels.indexOf(`${pooling} + ${activation}`);
        return index === -1 ? null : source.data[index] * 100;
    }),

    min: activations.map(activation => {
        const index = results.labels.indexOf(`${pooling} + ${activation}`);
        return index === -1 ? null : source.min[index] * 100;
    }),

    max: activations.map(activation => {
        const index = results.labels.indexOf(`${pooling} + ${activation}`);
        return index === -1 ? null : source.max[index] * 100;
    }),

    backgroundColor: i === 0 ? "#36A2EB" : "#FF6384",
    borderRadius: 4
}));
    
	
	
	// add max horizontal line for each
	datasets.slice().forEach(d => {
    const maxAccuracy = Math.max(...d.data.filter(v => v !== null));

    datasets.push({
        type: "line",
        label: `Best ${d.label}: ${maxAccuracy.toFixed(2)}%`,
        data: activations.map(() => maxAccuracy),
        borderColor: d.backgroundColor,
        borderDash: [5, 5],
        borderWidth: 2,
        pointRadius: 0,
        fill: false
    });
});
	



	
    new Chart(document.getElementById(`${dataset}TestChart`), {
        type: "bar",
        data: { labels: activations, datasets },
		    plugins: [errorBars],

        options: {
            responsive: true,
            plugins: {
                title: {
                    display: true,
                    text: `Test Accuracy on ${dataset}`
                },
                
                tooltip: {
			    callbacks: {
			        label: context => {
			            const d = context.dataset;
			            const i = context.dataIndex;
			
			            if (!d.min || !d.max)
			                return `${d.label}: ${context.parsed.y.toFixed(2)}%`;
			
			            return [
			                `${d.label}`,
			                `Mean: ${d.data[i].toFixed(2)}%`,
			                `Min: ${d.min[i].toFixed(2)}%`,
			                `Max: ${d.max[i].toFixed(2)}%`,
			                `Range: ${(d.max[i] - d.min[i]).toFixed(2)} pp`
			            ];
			        }
			    }
			}
            },
            
            scales: {
                y: {
              	    beginAtZero: false,
                    ticks: {
                        callback: value => value.toFixed(1) + "%"
                    },
                    title: {
                        display: true,
                        text: "Test Accuracy (%)"
                    }
                }
            }
            
        }
    });
}

Object.entries(results).forEach(([dataset, data]) => {
    createValidationChart(dataset, data.valAccuracy, "accuracy");
    createValidationChart(dataset, data.valLoss, "loss");
    createTestChart(dataset, data.test);
});



</script>