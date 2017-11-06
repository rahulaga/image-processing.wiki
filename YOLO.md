Starting from my [forked version](https://github.com/rahulaga/darknet) and following the steps from [Yolo](https://pjreddie.com/darknet/yolo/).

```
git clone https://github.com/rahulaga/darknet
cd darknet
make
wget https://pjreddie.com/media/files/yolo.weights
./darknet detect cfg/yolo.cfg yolo.weights
```
Supply the images path.
```
bowl: 64%
dog: 80%
cat: 65%
```
![Yolo output](https://github.com/rahulaga/image-processing/blob/master/yolo/output/yolo-1.png)
```
person: 71%
sofa: 27%
```
![Yolo output](https://github.com/rahulaga/image-processing/blob/master/yolo/output/yolo-2.png)
```
dog: 43%
cat: 65%
```
![Yolo output](https://github.com/rahulaga/image-processing/blob/master/yolo/output/yolo-3.png)





