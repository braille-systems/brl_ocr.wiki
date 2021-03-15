# Braille OCR

## Objective

Angelina Dataset (see "links" section) consists of 240 labeled images with Braille text (colored, 96 dpi, usually 1024x1344 or 1024x1376 pixels), divided into a train set (212 pictures) and a validation set (28 pictures). Braille text is written in a 6-dot code, each letter is formed by 1 to 6 raized dots located in a 2*3 cell. A label corresponds to a single character; the character location is defined by two points (its upper left and lower right corners). An image may contain recto as well as verso dots; only recto dots should be detected.

|    Double-sided Braille book    |    Single-sided Braille writing    |
| --- | --- |
| ![Double-sided Braille book](https://user-images.githubusercontent.com/23435506/107680550-0beba000-6caf-11eb-95c6-d1c8c5411180.jpg)| ![Single-sided Braille writing](https://user-images.githubusercontent.com/23435506/107680534-068e5580-6caf-11eb-9392-8d1409f72791.jpg)|

The primary goal is to build a detector that recognizes Braille characters on validation images with high accuracy (in accordance with the IoU loss), presumably using the training dataset.

The next goal, which I will aim only if I succeed in the first one, is to add more images to the Angelina Dataset which contain Braille characters not only from books and Braille paper sheets but also those from Braille plates and other materials such as Braille Contraction cards used by students; then build a new detection system that will perform well on the new data, too.

In addition, I plan to combine the dataset with unlabeled images that I will shoot at home, in the Library for the Blind, Rehabilitation Center For The Blind, etc., in order to improve the detection performance using semi-supervised learning (e.g. semi-supervised data mining).

<details>
<summary>Examples of Braille text recognition (pages from the book by V. V. Golubina)</summary>

Raw input images are on the left and corresponding results (produced by AngelinaReader software) are on the right. <br>
There are few mistakes but in general the result reflects the true mapping.

<img alt="p42" src="https://user-images.githubusercontent.com/23435506/107842698-34ba8500-6dd6-11eb-9c27-298b839b0130.JPG" width=300>  <img alt="p42 marked" src="https://user-images.githubusercontent.com/23435506/107842829-3769aa00-6dd7-11eb-98c6-58a88f438d2a.jpg" width=300><br>
<img alt="p44" src="https://user-images.githubusercontent.com/23435506/107842699-34ba8500-6dd6-11eb-91ab-77429dcf4b26.JPG" width=300>  <img alt="p44 marked" src="https://user-images.githubusercontent.com/23435506/107842830-38024080-6dd7-11eb-88ae-2516f1102f06.jpg" width=300><br>
<img alt="p46" src="https://user-images.githubusercontent.com/23435506/107842700-35531b80-6dd6-11eb-877e-e7b905a13ca9.JPG" width=300>  <img alt="p46 marked" src="https://user-images.githubusercontent.com/23435506/107842831-389ad700-6dd7-11eb-9e9b-da93d434dacd.jpg" width=300><br>
<img alt="p48" src="https://user-images.githubusercontent.com/23435506/107842686-2ec4a400-6dd6-11eb-8382-9eee38b467ff.JPG" width=300>  <img alt="p48 marked" src="https://user-images.githubusercontent.com/23435506/107842832-389ad700-6dd7-11eb-8d9d-eb9c5d31692d.jpg" width=300><br>
<img alt="p50" src="https://user-images.githubusercontent.com/23435506/107842690-32582b00-6dd6-11eb-8f1f-9c9611269581.JPG" width=300>  <img alt="p50 marked" src="https://user-images.githubusercontent.com/23435506/107842833-389ad700-6dd7-11eb-8dd7-bf06ea3bc42c.jpg" width=300><br>
<img alt="p51" src="https://user-images.githubusercontent.com/23435506/107842691-32f0c180-6dd6-11eb-9d67-fb32b54222d7.JPG" width=300>  <img alt="p51 marked" src="https://user-images.githubusercontent.com/23435506/107842834-39336d80-6dd7-11eb-92d9-856e5a7ea01c.jpg" width=300><br>
<img alt="p52" src="https://user-images.githubusercontent.com/23435506/107842693-32f0c180-6dd6-11eb-91c2-854a9017bf4e.JPG" width=300>  <img alt="p52 marked" src="https://user-images.githubusercontent.com/23435506/107842835-39336d80-6dd7-11eb-9836-47a7529ddb50.jpg" width=300><br>
<img alt="p53" src="https://user-images.githubusercontent.com/23435506/107842694-33895800-6dd6-11eb-8555-696435cd1844.JPG" width=300>  <img alt="p53marked" src="https://user-images.githubusercontent.com/23435506/107842836-39336d80-6dd7-11eb-9aaa-9809409c44e4.jpg" width=300><br>
<img alt="p54" src="https://user-images.githubusercontent.com/23435506/107842695-3421ee80-6dd6-11eb-9094-6c9a553ce7d8.JPG" width=300>  <img alt="p54 marked" src="https://user-images.githubusercontent.com/23435506/107842837-39cc0400-6dd7-11eb-92b4-5ba0e11079aa.jpg" width=300><br>
<img alt="p55" src="https://user-images.githubusercontent.com/23435506/107842696-3421ee80-6dd6-11eb-90c4-e44af3ecfc07.JPG" width=300>  <img alt="p55 marked" src="https://user-images.githubusercontent.com/23435506/107842839-39cc0400-6dd7-11eb-9c0a-5fb862eb4af0.jpg" width=300><br>

</details>

## Links
### Braille OCR
- [Angelina Braille Reader, the state-of-the-art Braille OCR system | GitHub](https://github.com/IlyaOvodov/AngelinaReader)
- [Angelina Dataset | GitHub](https://github.com/IlyaOvodov/AngelinaDataset)
- [DataSet of Braille Images mod. Ilya Ovodov | GitHub](https://github.com/IlyaOvodov/DSBI)
- [Elena Fomina's Flutter cross-platform Braille OCR app | git.asi.ru](https://git.asi.ru/ElenaFomina/Braille)
- [Braille data collection | git.asi.ru](https://git.asi.ru/tasks/world-ai-and-data-challenge/braille-text-optical-recognition/)
- [Braille OCR system | GitHub](https://github.com/sudarshansunder/Braille-OCR)
- [Braille Character Dataset | Kaggle](https://www.kaggle.com/shanks0465/braille-character-dataset)
- [Braille Classifier (Keras) | Kaggle](https://www.kaggle.com/kwisatzhaderach/braille-classifier-keras/)
- [Braille tiles recognition (R-CNN, PyTorch) | GitHub + Jupyter Notebook Viewer](https://nbviewer.jupyter.org/github/braille-systems/tiles-recognition/blob/rcnn/rcnn/rcnn.ipynb)
- [Optical Braille recognition | Wikipedia](https://en.wikipedia.org/wiki/Optical_braille_recognition)
### Semi-Supervised Learning
- [Awesome SSL resources | GitHub](https://github.com/yassouali/awesome-semi-supervised-learning)
## Papers
### Braille OCR
- [Optical Braille Recognition Using Object Detection
CNN | Ilya G. Ovodov | ArXiV, 2020](https://arxiv.org/abs/2012.12412)
- [Optical Braille Recognition Based on Semantic Segmentation Network with Auxiliary Learning Strategy | Xiandong Wang et al | ResearchGate, 2020](https://www.researchgate.net/publication/343270074_Optical_Braille_Recognition_Based_on_Semantic_Segmentation_Network_with_Auxiliary_Learning_Strategy) (the same people that made DSBI)
- [Smart OCR for Visually Challenged People| Devarsh Bhupatkar et al | SemanticScholar, 2019](https://www.semanticscholar.org/paper/Smart-OCR-for-Visually-Challenged-People-Bhupatkar-Desai/edadddd5a1dfbab56781bae1f0de09868bfba58e)
- [DSBI: Double-Sided Braille Image Dataset and Algorithm Evaluation for Braille Dots Detection | Renqiang Li et al | ArXiV, 2018](https://arxiv.org/abs/1811.10893)
- [A Novel and Efficient Algorithm to Recognize Any Universally Accepted Braille Characters: A Case with Kannada Language | C.N. Ravi Kumar | IEEEXplore, 2014](https://ieeexplore.ieee.org/document/6754891)
- [Software algorithm prototype tor optical recognition of embossed Braille | L. Wong et al | ResearchGate, 2004](https://www.researchgate.net/publication/4090301_Software_algorithm_prototype_tor_optical_recognition_of_embossed_Braille)
- [A BRAILLE O.C.R. FOR BLIND PEOPLE | X. F. Hermida et al | SemanticScholar, 2003](https://www.semanticscholar.org/paper/A-BRAILLE-O.C.R.-FOR-BLIND-PEOPLE-Hermida-Rodr%C3%ADguez/b8883866d373f50cb88e3b6311e68a900cc6e1ae)
- [A Braille O.C.R. for Blind People | X. F. Hermida et al | ResearchGate, 1996 ](https://www.researchgate.net/publication/233905775_A_Braille_OCR_for_Blind_People)
### Semi-Supervised Learning
- [List of papers on SSL for object detection (part of Awesome SSL) | GitHub, updated in 2021](https://github.com/yassouali/awesome-semi-supervised-learning#object-detection)
- [Consistency-based Semi-supervised Learning for Object detection | Jisoo Jeong et al | NeurIPS proceedings, 2019 ](https://papers.nips.cc/paper/2019/hash/d0f4dae80c3d0277922f8371d5827292-Abstract.html)
- [Watch and Learn: Semi-Supervised Learning of Object Detectors from Videos | Ishan Misra et al | ArXiV, 2015](https://arxiv.org/abs/1505.05769)
### Miscellaneous
- [Object Detection with Deep Learning: A Review | Zhong-Qiu Zhao et al | ArXiV, 2018](https://arxiv.org/abs/1807.05511)