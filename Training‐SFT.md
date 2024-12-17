## 数据集准备
我们提供了一个可供EasyAnimate进行SFT训练的图文数据集。

这是一个人像的[Minimalism](https://pai-aigc-photog.oss-cn-hangzhou.aliyuncs.com/easyanimate/asset/v2/Minimalism.zip)极简风数据集，共包含约20张图片，其中demo如下所示：

![请添加图片描述](https://img-blog.csdnimg.cn/direct/0a80e896a868481e9c1ee9a476d650a4.png)

数据集中已经提供了标注信息。我们可以将其放置在datasets目录下，如下图所示。

![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/2c63b899cafd4ad39743d3a3dc301b10.png)

在这里我们即可使用**相对路径也可以使用绝对路径**，为了不同机器的使用方便，这里我使用了相对路径。

如果同学们期待使用自己的数据集进行训练，训练准备数据集json文件，数据集json文件的格式如下：
```json
[
    {
      "file_path": "videos/00000001.mp4",
      "text": "A group of young men in suits and sunglasses are walking down a city street.",
      "type": "video"
    },
    {
      "file_path": "train/00000001.jpg",
      "text": "A group of young men in suits and sunglasses are walking down a city street.",
      "type": "image"
    },
    .....
]
```
其中，file_path指的是文件的路径，type指的是文件的种类，有video和image两种，text指的是视频对应的描述。

## 训练sh文件修改
SFT训练需要使用到scripts/train.sh文件，我们首先更新其中的MODEL_NAME、DATASET_NAME和DATASET_META_NAME。
- MODEL_NAME指向了模型的权重文件，这里我们以EasyAnimateV5-7b为例进行演示。
- DATASET_NAME指向了数据集相对路径的根目录，以本文的摆放路径为例，直接指定EasyAnimate的根目录即可，即"./"
- DATASET_META_NAME指向了数据集对应的json文件，指向Minimalism下的json文件，即"datasets/Minimalism/metadata_add_width_height.json"即可。

![image](https://github.com/user-attachments/assets/e5ff237e-7c17-4da5-ab27-d81b636148d9)

不同的显卡有可以有不同设置方案，本文先以24G显卡（对应A10、3090、4090、4090D显卡）为例，讲述EasyAnimate最低的SFT训练需求，当使用A100、A800和H800时，可以根据自身需要调整参数。

- SFT可以选择全参数训练也可以选择部分参数训练，由于24G显卡显存不足，无法支持全参数训练，因此设置trainable_modules，仅仅训练部分参数。
- 进一步减少显存需求，在这里我们开启low_vram减少显存需求，在无用text encoder和vae时，将其offload到cpu上。
- 进一步减少显存需求，在这里我们开启deepspeed zero2进行训练，在参数中加入deepspeed。
- 由于训练的是图片，将对应video_sample_n_frames设置为1。

![image](https://github.com/user-attachments/assets/0003fd04-5f49-478c-b7f8-fc08bfaee1fb)

24G显卡SFT训练sh具体为：
```sh
export MODEL_NAME="models/Diffusion_Transformer/EasyAnimateV5-7b-zh-InP"
export DATASET_NAME=""
export DATASET_META_NAME="datasets/Minimalism/metadata_add_width_height.json"
export NCCL_IB_DISABLE=1
export NCCL_P2P_DISABLE=1
NCCL_DEBUG=INFO

# When train model with multi machines, use "--config_file accelerate.yaml" instead of "--mixed_precision='bf16'".
accelerate launch --use_deepspeed --deepspeed_config_file config/zero_stage2_config.json --deepspeed_multinode_launcher standard scripts/train.py \
  --pretrained_model_name_or_path=$MODEL_NAME \
  --train_data_dir=$DATASET_NAME \
  --train_data_meta=$DATASET_META_NAME \
  --config_path "config/easyanimate_video_v5_magvit_multi_text_encoder.yaml" \
  --image_sample_size=1024 \
  --video_sample_size=256 \
  --token_sample_size=512 \
  --video_sample_stride=3 \
  --video_sample_n_frames=1 \
  --train_batch_size=1 \
  --video_repeat=1 \
  --gradient_accumulation_steps=1 \
  --dataloader_num_workers=8 \
  --num_train_epochs=100 \
  --checkpointing_steps=100 \
  --learning_rate=2e-05 \
  --lr_scheduler="constant_with_warmup" \
  --lr_warmup_steps=100 \
  --seed=42 \
  --output_dir="output_dir" \
  --gradient_checkpointing \
  --mixed_precision="bf16" \
  --adam_weight_decay=5e-3 \
  --adam_epsilon=1e-10 \
  --vae_mini_batch=1 \
  --max_grad_norm=0.05 \
  --random_hw_adapt \
  --training_with_video_token_length \
  --not_sigma_loss \
  --enable_bucket \
  --uniform_sampling \
  --use_deepspeed \
  --train_mode="inpaint" \
  --low_vram \
  --trainable_modules "transformer_blocks.0."
```

如果使用80G的A100与A800进行SFT则可以全量finetune 7b模型。可以使用如下的sh：
```sh
export MODEL_NAME="models/Diffusion_Transformer/EasyAnimateV5-7b-zh-InP"
export DATASET_NAME=""
export DATASET_META_NAME="datasets/Minimalism/metadata_add_width_height.json"
export NCCL_IB_DISABLE=1
export NCCL_P2P_DISABLE=1
NCCL_DEBUG=INFO

# When train model with multi machines, use "--config_file accelerate.yaml" instead of "--mixed_precision='bf16'".
accelerate launch --use_deepspeed --deepspeed_config_file config/zero_stage2_config.json --deepspeed_multinode_launcher standard scripts/train.py \
  --pretrained_model_name_or_path=$MODEL_NAME \
  --train_data_dir=$DATASET_NAME \
  --train_data_meta=$DATASET_META_NAME \
  --config_path "config/easyanimate_video_v5_magvit_multi_text_encoder.yaml" \
  --image_sample_size=1024 \
  --video_sample_size=256 \
  --token_sample_size=512 \
  --video_sample_stride=3 \
  --video_sample_n_frames=1 \
  --train_batch_size=1 \
  --video_repeat=1 \
  --gradient_accumulation_steps=1 \
  --dataloader_num_workers=8 \
  --num_train_epochs=100 \
  --checkpointing_steps=100 \
  --learning_rate=2e-05 \
  --lr_scheduler="constant_with_warmup" \
  --lr_warmup_steps=100 \
  --seed=42 \
  --output_dir="output_dir" \
  --gradient_checkpointing \
  --mixed_precision="bf16" \
  --adam_weight_decay=5e-3 \
  --adam_epsilon=1e-10 \
  --vae_mini_batch=1 \
  --max_grad_norm=0.05 \
  --random_hw_adapt \
  --training_with_video_token_length \
  --not_sigma_loss \
  --enable_bucket \
  --uniform_sampling \
  --use_deepspeed \
  --train_mode="inpaint" \
  --trainable_modules "."
```

## 开始训练
开始训练的流程较为简单，在配置好的环境下直接sh scripts/train.sh即可。

![image](https://github.com/user-attachments/assets/06f875ec-e3c3-4db3-acb8-1f4ad912d732)

开始训练后如下所示：

![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/c78db608bc62401d8e937e1db5fcb393.png)

## 训练结果预测
我们首先将训练好的权重移动到指定的文件夹。

![](https://img-blog.csdnimg.cn/direct/98449c274de74bf29b287b907129f0a9.png)

然后python app.py启动webui，在页面上进行选择。

![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/af1c5e85f35c47ce98cd294d84ab282a.png)

![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/3352b0c14f45459fb35156fb32ebd51d.png)

点击下方的生成即可获得结果。

[生成结果](https://pai-aigc-photog.oss-cn-hangzhou.aliyuncs.com/easyanimate/asset/v2/001.mp4)