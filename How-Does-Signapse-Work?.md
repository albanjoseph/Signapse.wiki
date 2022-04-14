# Processing Architecture

The main effort in software architecture design has been for the Signapse video processing pipeline. A basic pipeline is shown in the diagram below. The initial element, `Camera` creates events, these are passed along pipeline links and consumed by the GUI; along the way, various pipeline links process these events, modifying the data and passing downstream. Callbacks deal with the type `Scene`, this has been created to store information about a given camera frame including metadata and the frame pixel values. 

<p align="center">
  <img src="https://github.com/albanjoseph/Signapse/blob/dev/images/pipeline.png" />
</p>

Pipeline links have been crafted to adhere strongly to SOLID object-oriented principles. This can be described by the inheritance hierarchy, shown by the UML diagram below. At the top, the basic interface, `SceneCallback` defines a pure virtual function, `NextScene()` which allows an inheriting class to be the recipient of a `Scene` via a callback. The derived class, `PipelineLink` adds the method `RegisterCallback`; this enables transmission and reception of `Scene` objects, suitable for intermediate video processing stages. These interfaces are then further derived to produce pipeline elements that are interchangeable and serve a common interface. The `Camera` object inherits `PipelineLink` and adds functionality to interface with camera hardware, the `PreProcessor` object handles image processing required (including pixel formatting and drawing rectangles). `LinkSplitter` inherits `PipelineLink` while adding a secondary callback so that a scene may be passed to two further elements (NOTE: this is pass-by-reference, `LinkSplitter` does not allocate heap memory). For latency-bound elements, the `SchedulableLink` has been derived from `PipelineLink` this is further described in section (whatever). `GUI` inherits `SceneCallback` as it has no requirement to pass scenes further downstream. 

<p align="center">
  <img src="https://github.com/albanjoseph/Signapse/blob/dev/images/classSceneCallback__inherit__graph.png" />
</p>

The remaining application logic constructs this pipeline in the arrangement shown below.

</br>

<p align="center">
  <img src="https://github.com/albanjoseph/Signapse/blob/dev/images/pipeline2.png" />
</p>



# Neural Network Classifier
To recognise hand signs in the camera feed, Signapse makes use of a Convolutional Neural Network (CNN) classifier. This is an image processing neural network that produces an output for the likelihood of what sign is within the input image. This necessitates video processing to be performed on a per-image basis; a large motivation for our video pipeline structure. CNNs classifiers typically output multiple values with a range of confidences, we simplify this to one (maximum confidence) value per input. To keep things simple, we have decided to only classify between a set of alphabet hand signs with a view to expand to more complex signs in the future. 

## Architecture
After some experimentation, we found the best architecture to use was a MobileNetv2 model. This network is suitably lightweight for real-time applications while still providing enough grunt for distinguishing between 26 hand signs in the alphabet. The academic paper for MobileNetv2 is available [here](https://arxiv.org/abs/1801.04381). Our instance of MobileNetv2 is generated with [TensorFlow](https://www.tensorflow.org/) and [Keras](https://keras.io/) and exported to the `.pb` (protobuf) format for use with OpenCV runtime. 

## Dataset
Our MobileNetv2 instance is trained using a transfer learning approach. The initial network is trained on the ImageNet dataset (available [here](https://image-net.org/)) and further learning is performed on a freely available ASL dataset (available on Kaggle [here](https://www.kaggle.com/datasets/grassknoted/asl-alphabet)). 

<## Training Results>
<add some of the graphs from the training script>

## Try it Out! 
You can try out training the model on the dataset and exporting into the OpenCV format! Have a look in the `README.md` in [`Signapse/tools/neural_network_training/`](https://github.com/albanjoseph/Signapse/tree/solid-check/tools/neural_network_training). We are excited for others to get involved and contribute new CNNs with capability for more sign distinguishing, please check it out!  
