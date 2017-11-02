Applying the pre-trained Haar Cascade [data](https://github.com/opencv/opencv/tree/master/data/haarcascades) in OpenCV to some [cat images and faces](../tree/master/images) gives ok results with defaults. Based on [OpenCV docs](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_objdetect/py_face_detection/py_face_detection.html)

    python haar_cascade.py -i ../images/cat01.jpg ../images/cat02.jpg ../images/cat03.jpg -c data/haarcascade_frontalcatface.xml`

![Cats](https://github.com/rahulaga/image-processing/blob/master/haar-cascade/output/cats.png)

    python haar_cascade.py -i ../images/face03.jpg ../images/face01.jpg ../images/face02.jpg -c data/haarcascade_frontalface_default.xml data/haarcascade_eye.xml

![Faces](https://github.com/rahulaga/image-processing/blob/master/haar-cascade/output/faces.png)

Obviously needs some improvements. There are a number of levers you can tweak.
