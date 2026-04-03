Lab Assignment 4: Object Detection Evolution: From R-CNN to YOLO

Name-Shubham Joshi
Student id-202511048

Summary- 
Redundancy Elimination: The transition from R-CNN to Fast R-CNN demonstrated how sharing convolutional features across the entire image removes the massive computational bottleneck of processing overlapping regions independently.

Integrated Proposals: Through Faster R-CNN, the project illustrated how internalizing the region proposal process within the network itself replaces slow, external CPU-bound heuristics with a trainable, GPU-accelerated component.

Single-Shot Regression: The implementation of YOLO highlighted a fundamental shift in strategy, treating detection as a single regression problem that maps pixels directly to coordinates and class probabilities in one forward pass.

Greedy Optimization: The development of a custom Non-Maximum Suppression algorithm and Intersection over Union metric provided hands-on experience in the post-processing logic required to prune redundant detections and refine model output.
