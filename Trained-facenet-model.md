
Trained facenet model 20190410-013706
https://github.com/sMedX/FaceNet/releases/tag/0.1

Validation
Dataset /media/a/datasets/megaface/megaface_mtcnnaligned_160

Number of folders 300

Number of images 54389

Distance metric: 1

Subtract mean: True

Accuracy: 0.99253+-0.00062

Validation rate: 0.84956+-0.01426 @ FAR=0.00134

Area Under Curve (AUC): 0.96189

Equal Error Rate (EER): 0.07645

Arguments
seed: 666
min_nrof_val_images_per_class: 0
validation_set_split_ratio: 0.01
learning_rate_decay_epochs: 100
batch_size: 90
keep_probability: 0.4
gpu_memory_fraction: 1.0
random_rotate: True
lfw_pairs: data/pairs.txt
log_histograms: False
epoch_size: 1000
random_crop: False
lfw_distance_metric: 1
lfw_dir: /media/a/datasets/lfw_mtcnnalign_160
max_nrof_epochs: 500
filter_percentile: 100.0
prelogits_hist_max: 10.0
prelogits_norm_loss_factor: 0.0
moving_average_decay: 0.9999
image_size: 160
center_loss_factor: 0.0
prelogits_norm_p: 1.0
learning_rate: -1.0
lfw_batch_size: 100
filter_min_nrof_images_per_class: 0
filter_filename: 
validate_every_n_epochs: 5
center_loss_alfa: 0.95
data_dir: /media/a/datasets/vggface2/train_mtcnn_182
lfw_subtract_mean: True
random_flip: True
use_fixed_image_standardization: True
models_base_dir: /media/a/models/facenet
weight_decay: 0.0005
nrof_preprocess_threads: 4
learning_rate_decay_factor: 1.0
embedding_size: 512
logs_base_dir: None
lfw_nrof_folds: 10
model_def: facenet.models.inception_resnet_v1
optimizer: ADAM
learning_rate_schedule_file: data/learning_rate_schedule_classifier_vggface2.txt
pretrained_model: None
lfw_use_flipped_images: True

Refision info
arguments: /home/ruslan/Faces/FaceNet/facenet/train_softmax.py --model_def facenet.models.inception_resnet_v1 --data_dir /media/a/datasets/vggface2/train_mtcnn_182 --image_size 160 --lfw_dir /media/a/datasets/lfw_mtcnnalign_160 --models_base_dir /media/a/models/facenet --learning_rate_schedule_file data/learning_rate_schedule_classifier_vggface2.txt --optimizer ADAM --learning_rate -1 --max_nrof_epochs 500 --batch_size 90 --keep_probability 0.4 --random_flip --random_rotate --use_fixed_image_standardization --weight_decay 5e-4 --embedding_size 512 --lfw_distance_metric 1 --lfw_use_flipped_images --lfw_subtract_mean --validation_set_split_ratio 0.01 --validate_every_n_epochs 5
--------------------
tensorflow version: 1.13.1
--------------------
git hash: b'876c71bab6c10d44d9433e1f1e1eb8ba21e38d4e'