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

```
FROM ultralytics/yolov5:latest

RUN conda install -c conda-forge/label/cf202003 nodejs

RUN pip install -q tensorboard==2.2.1
RUN pip install -q jupyterlab jupyter_tensorboard ipywidgets

RUN jupyter nbextension enable --py widgetsnbextension
RUN jupyter labextension install @jupyter-widgets/jupyterlab-manager

RUN jupyter labextension install jupyterlab_tensorboard

ENTRYPOINT ["jupyter","lab","--no-browser","--ip=0.0.0.0","--port=8888"]
```