# How to hack machine learning in JS

Hey guys, this section will point you to resources for [tensorflow.js](https://js.tensorflow.org/) - which will be our main ml toolkit!

## TensorFlow in JS

- [Introduction to TensorFlow.js](https://beta.observablehq.com/@nsthorat/introduction-to-deeplearn-js)
- [Further introduction to tfjs API](https://beta.observablehq.com/@zaidalyafeai/an-intractive-introduction-to-tensorflow-js)
- [More Tutorials](https://js.tensorflow.org/tutorials/)

## Designing an API for ML kits

We aim to implement all algorithms with [tfjs layers](https://github.com/tensorflow/tfjs-layers), while exposing a [keras-like API](https://www.tensorflow.org/api_docs/python/tf/keras/Model):

- `.fit()` for training
- `.predict()` for inference

More infos [here](https://js.tensorflow.org/tutorials/tfjs-layers-for-keras-users.html)


## Goals for the Hack

### JS implementations
- Implement *Gradient Boosting Trees*
- Implement *Hyperparameter/Model Search*
- Implement *Confusion Matrices / Cross Validation*

### Pretrained Model (from python in js)
- Implement and train nn on BBBC021 and port it to tensorflow.js [[Link to cropped cells](https://drive.google.com/file/d/0BzqMoW6EWwvoQVgyQnlYMVRFYjA/view?usp=sharing)][
[Link to Metadata](https://data.broadinstitute.org/bbbc/BBBC021/)]
[Link to the compressed Metadata](https://drive.google.com/file/d/1jvlCHWIcvwMd4LONWe_qVp6tPJJcvJd_/view?usp=sharing)]
- Implement and train FCNN or Mask R-CNN on Malaria Dataset [[Link to Malaria Dataset](https://github.com/broadinstitute/keras-rcnn)]

@daviddao

### Cool examples

Yolo9000 in the browser [Link](https://modeldepot.github.io/tfjs-yolo-tiny-demo/)
Mobile Net Layer Visualisation [Link](https://beta.observablehq.com/@nsthorat/visualizing-activations-of-mobilenet-with-tensorflow-js)