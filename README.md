# Cross-Dataset Generalization of CNNs for MRI-Based Cognitive Impairment Classification: A Reciprocal OASIS-1 and OASIS-2 Study
A reciprocal cross-dataset deep learning study investigating the generalization of CNN-based cognitive impairment classification using structural MRI from the OASIS-1 and OASIS-2 datasets. The project evaluates model performance across cohorts through participant-level validation.

<p align="center">
  <img src="Figures/Workflow.png" width="100%">
</p>
<h2>Introduction</h2>

<p align="justify">
<B>Cognitive decline </B>refers to a gradual reduction in cognitive abilities such as memory, thinking, and reasoning. It can affect an individual's ability to perform everyday activities and is commonly assessed using clinical measures such as the <B>Clinical Dementia Rating (CDR)</B>. In this project, CDR scores are used to distinguish cognitively normal participants (CDR = 0) from participants showing cognitive impairment (CDR ≥ 0.5).
</p>

<p align="justify">
This project investigates the cross-dataset generalization of Convolutional Neural Networks (CNNs) for MRI-based cognitive impairment classification using structural brain MRI from the OASIS-1 and OASIS-2 datasets. Two reciprocal experiments are conducted, where a model trained on one dataset is evaluated on the other. This approach examines how well the learned patterns transfer across different datasets and assesses the reliability of CNN-based classification beyond the training cohort.
</p>

<p align="justify">
The study focuses on participant-level classification using selected MRI slices, with predictions aggregated across multiple slices to obtain a single classification for each participant. The objective is to evaluate model performance across datasets and understand the challenges associated with generalization in neuroimaging-based cognitive impairment classification.
</p>


<h2>Neuroimaging Data Sources</h2>

<p align="justify">
This study uses two publicly available structural MRI datasets from the Open Access Series of Imaging Studies (OASIS): <a href="https://sites.wustl.edu/oasisbrains/home/oasis-1/" target="_blank"><B>OASIS-1</B></a> and <a href="https://sites.wustl.edu/oasisbrains/home/oasis-2/" target="_blank"> <B>OASIS-2</B></a> . Both datasets provide brain MRI scans along with associated demographic and clinical information, making them suitable for investigating MRI-based cognitive impairment classification.
</p>

<p align="justify">
<strong>OASIS-1:</strong> The first dataset provides cross-sectional structural MRI data from 235 participants selected for this study. Based on their Clinical Dementia Rating (CDR), 135 participants were classified as cognitively normal (CDR = 0), while 100 were classified as CDR-positive (CDR ≥ 0.5).
</p>

<p align="justify">
<strong>OASIS-2:</strong> The second dataset provides longitudinal MRI and clinical information. For this study, baseline MRI scans from 150 participants were selected. Among these, 85 participants had a CDR score of 0, while 65 had a CDR score of 0.5 or above.
</p>

<p align="justify">
Both datasets were processed using a consistent preprocessing pipeline to obtain two-dimensional sagittal MRI slices. The resulting datasets contain 10 selected slices per participant, providing 2,350 images from OASIS-1 and 1,500 images from OASIS-2. These processed images form the basis of the subsequent training and evaluation experiments.
</p>
<p align="center">
  <img src="https://github.com/situ0214/Deep-Learning-Based-Cognitive-Impairment-Classification-A-Comparative-Study-of-OASIS-1-and-OASIS-2/blob/main/dataset%20processed_page-0001.jpg" width="100%">
</p>

<h2>Experimental Design and Model Configuration</h2>

<p align="justify">
The study follows a reciprocal cross-dataset evaluation strategy consisting of two independent experiments. Each experiment uses one dataset for model training and internal validation, while the other dataset is reserved for cross-dataset evaluation. This setup allows the model's ability to generalize across different neuroimaging cohorts to be examined in both directions.
</p>

<h3>1. Reciprocal Experimental Design</h3>

<p align="justify">
<strong>Experiment 1: OASIS-1 → OASIS-2</strong><br>
The OASIS-1 dataset is used for model development, with participants divided into training and internal validation subsets using an 80:20 split. The trained model is subsequently evaluated on the OASIS-2 dataset to examine its performance on an independent target cohort.
</p>

<p align="justify">
<strong>Experiment 2: OASIS-2 → OASIS-1</strong><br>
The experimental procedure is reversed, with OASIS-2 serving as the training and internal validation dataset, while OASIS-1 is used for cross-dataset evaluation.
</p>

<p align="justify">
Both experiments use separate CNN models initialized independently from scratch. No weights are transferred between the experiments, and the target dataset is not used during model training.
</p>

<h3>2. CNN Architecture</h3>

<p align="justify">
A custom Convolutional Neural Network (CNN) is developed to perform binary classification using the preprocessed two-dimensional MRI slices. The architecture consists of three convolutional blocks, each followed by a ReLU activation function and max-pooling operation. Adaptive average pooling is then applied, followed by fully connected layers and dropout for classification.
</p>

<p align="justify">
The network receives grayscale MRI images with an input resolution of 224 × 224 pixels and produces two output classes corresponding to cognitively normal and CDR-positive cognitive impairment.
</p>

<h3>3. Training Configuration</h3>

<p align="justify">
Both models are trained using the same configuration to maintain consistency across the experiments. The Cross-Entropy Loss function is used as the classification objective, while the Adam optimizer is employed for weight optimization.
</p>

<ul>
<li><strong>Input resolution:</strong> 224 × 224 pixels</li>
<li><strong>Input channels:</strong> 1 (grayscale)</li>
<li><strong>Number of classes:</strong> 2</li>
<li><strong>Optimizer:</strong> Adam</li>
<li><strong>Learning rate:</strong> 0.001</li>
<li><strong>Batch size:</strong> 16</li>
<li><strong>Training epochs:</strong> 20</li>
<li><strong>Loss function:</strong> Cross-Entropy Loss</li>
<li><strong>Dropout:</strong> 0.4</li>
<li><strong>Classification threshold:</strong> 0.5</li>
</ul>

<h3>4. Participant-Level Evaluation</h3>

<p align="justify">
Since each participant is represented by 10 MRI slices, predictions are aggregated at the participant level rather than treating individual slices as independent observations. The model generates a class probability for each slice, and the probabilities of all 10 slices are averaged to obtain a single participant-level prediction. A classification threshold of 0.5 is then applied to determine the predicted class.
</p>
<p align="center">
  <img src="Figures/01_learning_curves.png" width="100%">
</p>

<p align="justify">
This evaluation procedure is followed for both internal validation and cross-dataset testing. Model performance is assessed using accuracy, precision, recall, F1-score and the area under the Receiver Operating Characteristic curve (ROC-AUC).
</p>
<h2>Experimental Results</h2>

<p align="justify">
The following table presents the participant-level performance of the two reciprocal experiments, covering internal validation and cross-dataset evaluation. All performance metrics are reported using accuracy, precision, recall, F1-score and ROC-AUC.
</p>

<p align="center"><strong>Table 1. Participant-level performance across reciprocal experiments.</strong></p>

<table>
<thead>
<tr>
<th align="left">Experiment</th>
<th align="left">Evaluation</th>
<th align="right">N</th>
<th align="right">Accuracy</th>
<th align="right">Precision</th>
<th align="right">Recall</th>
<th align="right">F1-score</th>
<th align="right">ROC-AUC</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2">OASIS-1 → OASIS-2</td>
<td>Internal</td>
<td align="right">47</td>
<td align="right">0.6170</td>
<td align="right">0.5417</td>
<td align="right">0.6500</td>
<td align="right">0.5909</td>
<td align="right">0.7000</td>
</tr>
<tr>
<td>Cross-dataset</td>
<td align="right">150</td>
<td align="right">0.6933</td>
<td align="right">0.7568</td>
<td align="right">0.4308</td>
<td align="right">0.5490</td>
<td align="right">0.7350</td>
</tr>
<tr>
<td rowspan="2">OASIS-2 → OASIS-1</td>
<td>Internal</td>
<td align="right">30</td>
<td align="right">0.6000</td>
<td align="right">0.5333</td>
<td align="right">0.6154</td>
<td align="right">0.5714</td>
<td align="right">0.6697</td>
</tr>
<tr>
<td>Cross-dataset</td>
<td align="right">235</td>
<td align="right">0.6468</td>
<td align="right">0.5977</td>
<td align="right">0.5200</td>
<td align="right">0.5562</td>
<td align="right">0.6667</td>
</tr>
</tbody>
</table>
<p align="center">
  <img src="Figures/03_roc_curves.png" width="49%">
  <img src="Figures/05_confusion_matrices.png" width="49%">
</p>



<p align="justify">
<strong>Note:</strong> N denotes the number of participants evaluated. All metrics are calculated at the participant level by averaging the predicted probabilities across 10 MRI slices per participant. A classification threshold of 0.5 is used.
</p>
<h2>Conclusion</h2>

<p align="justify">
This project successfully developed and evaluated a CNN-based approach for MRI-based cognitive impairment classification using the OASIS-1 and OASIS-2 datasets. Two reciprocal experiments were performed to examine how well models trained on one dataset could classify participants from the other dataset. The use of multiple MRI slices and participant-level probability aggregation provided a consistent approach to generating individual predictions.
</p>

<p align="justify">
The OASIS-1 to OASIS-2 experiment achieved an external accuracy of 69.33% and an ROC-AUC of 0.7350, while the reverse experiment achieved an accuracy of 64.68% and an ROC-AUC of 0.6667. These results show that the CNN models were able to identify patterns associated with CDR-defined cognitive impairment across both datasets, although their performance varied depending on the direction of evaluation.
</p>

<p align="justify">
Overall, the project demonstrates the implementation of a complete deep learning pipeline, from MRI preprocessing and model training to participant-level prediction and cross-dataset evaluation. It also highlights the importance of evaluating models on independent datasets rather than relying only on internal validation results.
</p>

<h2>Limitations</h2>

<ul>
<li><p align="justify">The models were trained and evaluated on a relatively limited number of participants from two datasets.</p></li>

<li><p align="justify">Only selected MRI slices were used instead of complete three-dimensional brain volumes.</p></li>

<li><p align="justify">Differences in image resolution, voxel spacing, and acquisition characteristics between OASIS-1 and OASIS-2 may have influenced cross-dataset performance.</p></li>

<li><p align="justify">The models showed limited recall in some experiments, indicating that a proportion of participants with CDR-defined cognitive impairment were incorrectly classified.</p></li>

<li><p align="justify">The classification is based on CDR categories and does not establish an Alzheimer's disease diagnosis.</p></li>

<li><p align="justify">Further evaluation on larger and more diverse datasets is required to assess the consistency and reliability of the models.</p></li>
</ul>
<p><strong>Project Dashboard:</strong> <a href="https://cognitive-predict.streamlit.app/">Click here</a></p>
