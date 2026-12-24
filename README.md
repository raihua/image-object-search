# Image Object Search

A Python command-line tool that finds images by what is in them. It detects the objects in each image with a pre-trained MobileNet model, stores them in a SQLite index, and lets you search by object or find similar images.

```console
$ python image_search.py search car person
example_images/image2.jpg: car,person,truck
example_images/image5.jpg: car,person,traffic light
2 matches found.
```

> University project, 2023.

## Features

- **Add** an image and detect its objects, with labels from the COCO dataset (person, car, chair, dog and so on).
- **Search** for images that contain all, or at least one, of the objects you name.
- **Find similar** images, ranked by how closely their detected objects match.
- **List** every indexed image with its objects.

## Getting started

Tested on Linux with Python 3.11 and TensorFlow 2.15. The detection model and seven example images are included in the repository.

```bash
git clone https://github.com/raihua/image-object-search.git
cd image-object-search

python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt "tensorflow~=2.15.0"
```

TensorFlow is pinned here because version 2.22.1 crashed when loading the included model.

## Usage

Run commands from the project's root folder.

### Add images

```console
$ python image_search.py add example_images/image1.jpg
Detected objects chair,dining table,potted plant
```

The index is saved in `memory.db`. Delete that file to start again.

The examples below assume that all seven example images have been added.

### Search by object

By default, an image must contain every term. Use `--some` to match any of them.

```console
$ python image_search.py search --some cup car
example_images/image2.jpg: car,person,truck
example_images/image4.jpg: car
example_images/image5.jpg: car,person,traffic light
3 matches found.
```

Terms are lowercase. Put quotes around labels of more than one word, such as `"traffic light"`. The full list is in [`object_detector.py`](object_detector.py).

### Find similar images

`--k` sets how many results to return (default 1).

```console
$ python image_search.py similar --k 3 example_images/image1.jpg
1.0000 example_images/image1.jpg
0.5774 example_images/image7.jpg
0.4082 example_images/image3.jpg
```

### List the index

```bash
python image_search.py list
```

## How it works

```mermaid
flowchart LR
    CLI[Click CLI] --> M[ImageSearchManager]
    M --> IA[ImageAccess] --> F[(Image files)]
    M --> OD[ObjectDetection] --> MN[MobileNetDetector]
    M --> IX[IndexAccess] --> DB[(SQLite)]
    M --> ME[MatchingEngine] --> CS[CosineSimilarity]
    M --> OF[OutputFormatter]
```

To compare images, each one is turned into a list of 0s and 1s, with one position per object label. The similarity score is the cosine similarity of two lists, so it reflects which kinds of objects appear, not colours, layout or how many there are.

### Design

- **Strategy pattern:** the index, similarity measure and output format each sit behind an abstract base class. The detection model does too, so a new model or database can be added without changing the search logic.
- **Builder and dependency injection:** `ImageSearchManagerBuilder` assembles the parts and passes them to `ImageSearchManager`, so tests can replace them.

## Tests

```bash
python -m pytest
```

The 39 tests include runs of the real model, so the suite takes a few minutes.

## Limitations

- Images must be directly inside `example_images/`.
- An image that is already indexed appears as its own best match in `similar`.
- The model is reloaded for each detection, so adding many images is slow.

## Built with

Python, TensorFlow, SQLite, Click, NumPy, scikit-learn, Matplotlib and pytest.

## Credits

Object detection uses the pre-trained `ssdlite_mobilenet_v2_coco_2018_05_09` model from TensorFlow, trained on the [COCO dataset](https://cocodataset.org).
