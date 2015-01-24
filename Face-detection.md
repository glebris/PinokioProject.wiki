To detect faces, the Python interface of the library [OpenCV](http://opencv.org/) has been used. OpenCV is a free and open source computer vision library, released under BSD license, with hundreds of computer vision algorithm.

OpenCV includes some face detection functions. We used the [cv2.CascadeClassifier](http://docs.opencv.org/modules/objdetect/doc/cascade_classification.html?highlight=cascadeclassifier#cv2.CascadeClassifier) one. This function takes a path to a _.xml_ file which describe the classifier. We used the _haarcascade_frontalface_default.xml_ file distributed with OpenCV.

The output is a list of 4-tuples. Those tuples represent a rectangle center around the face. From this rectangle, a circle is calculated.


[back to implementation](Implementation)