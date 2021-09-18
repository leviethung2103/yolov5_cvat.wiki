Welcome to the yolov5_cvat wiki!

## How to setup the Yolov5-Training
Download the docker images
```bash
docker pull ghcr.io/leviethung2103/ai-models/yolov5_jupyterlab_train:0.3
```

Create a new folder `runs` and the run up the Docker container
```bash
docker run --restart always -dp 8887:8888 --ipc=host --gpus all -v "$(pwd)"/runs:/usr/src/ap/yolov5/runs yolov5_jupyterlab_train:0.3
```

## Reference

The image is built based on this one
https://github.com/NanoCode012/yolov5-jupyterlab/blob/master/Dockerfile