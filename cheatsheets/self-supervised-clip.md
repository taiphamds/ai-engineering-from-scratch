---
id: self-supervised-clip
title: Self-Supervised Vision, CLIP and Retrieval
code: SS
subtitle: Pretrain không có nhãn, căn chỉnh hình ảnh và văn bản, phân loại zero-shot, định hình các embedding và tìm kiếm chúng. PyTorch.
hue: 285
sources: phases/04-computer-vision/17-self-supervised-vision, phases/04-computer-vision/18-open-vocab-clip, phases/04-computer-vision/20-image-retrieval-metric, phases/12-multimodal-ai/02-clip-contrastive-pretraining
source_hash: 7c8ba7f92fca8ec6
---

## Families and models
type: concepts
from: phases/04-computer-vision/17-self-supervised-vision/docs/en.md, phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/12-multimodal-ai/02-clip-contrastive-pretraining/docs/en.md

- **Contrastive (SimCLR, MoCo, CLIP)**: kéo hai view lại gần nhau. Đẩy phần còn lại của batch ra xa.
- **Teacher-student (DINO, BYOL, iBOT)**: student khớp một teacher EMA. Không có negative.
- **Masked (MAE, BEiT, SimMIM)**: mask 75% các patch. Tái tạo các pixel.
- **CLIP**: các tháp hình ảnh và văn bản trong một không gian. 400M cặp web, không có nhãn.
- **SigLIP**: sigmoid mỗi cặp. Không all-gather. Huấn luyện tốt hơn tại các batch nhỏ.
- **Linear probe**: encoder đóng băng cộng một lớp tuyến tính. Đo chất lượng đặc trưng.
- **Probe top-1**: SimCLR ~71%, DINO ~77%, MAE ~76%, DINOv2 ~86%.
- **Truy xuất danh mục hoặc cá thể**: các embedding có sẵn hoạt động cho danh mục. Cá thể cần metric learning.

## CLIP two towers
type: architecture
from: phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/12-multimodal-ai/02-clip-contrastive-pretraining/docs/en.md

```arch
node | img | 1,1 | Image | batch of N | client
node | ienc | 2,1 | Image encoder | ViT or ResNet | model
node | inorm | 3,1 | L2 normalise | (N, D)
node | txt | 1,2 | Caption | N captions | client
node | tenc | 2,2 | Text encoder | transformer | model
node | tnorm | 3,2 | L2 normalise | (N, D)
node | sim | 4,1 | Similarity S | N x N, over tau
node | loss | 4,2 | Symmetric CE | (i2t + t2i) / 2
edge | img | ienc |
edge | ienc | inorm |
edge | txt | tenc |
edge | tenc | tnorm |
edge | inorm | sim |
edge | tnorm | sim |
edge | sim | loss | diagonal targets
```

## Formulas
type: concepts
from: phases/04-computer-vision/17-self-supervised-vision/docs/en.md, phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/12-multimodal-ai/02-clip-contrastive-pretraining/docs/en.md

- **InfoNCE**: $-\log \frac{\exp(\mathrm{sim}(z_i, z_j)/\tau)}{\sum_{k \ne i} \exp(\mathrm{sim}(z_i, z_k)/\tau)}$
- **Ma trận CLIP**: $S_{ij} = \cos(f(x_i), g(y_j)) / \tau$. Shape N x N.
- **CLIP loss**: CE trên các hàng cộng CE trên các cột, chia cho 2.
- **SigLIP**: $\log(1 + \exp(-y_{ij} \, \mathrm{sim}_{ij}))$ mỗi cặp, với $y_{ij} = \pm 1$.
- **DINO EMA**: $\theta_t \leftarrow m \, \theta_t + (1 - m) \, \theta_s$
- **Triplet**: $\max(0, \lVert f(a) - f(p) \rVert^2 - \lVert f(a) - f(n) \rVert^2 + \mathrm{margin})$
- **Cosine và L2**: $\lVert a - b \rVert^2 = 2 - 2 \cos(a, b)$ cho các vector đơn vị.
- **Recall@K**: tỷ phần các truy vấn có một kết quả khớp đúng trong top K.

## InfoNCE and MAE masking
type: annotated-code
lang: python
from: phases/04-computer-vision/17-self-supervised-vision/docs/en.md, phases/04-computer-vision/17-self-supervised-vision/code/main.py

```python
def info_nce(z1, z2, tau=0.1):                   # z1, z2 L2-normalised
    N, D = z1.shape
    z = torch.cat([z1, z2], dim=0)               # (2N, D)
    sim = z @ z.T / tau                          # (2N, 2N)
    mask = torch.eye(2 * N, dtype=torch.bool, device=z.device)
    sim = sim.masked_fill(mask, float("-inf"))   # no self match
    targets = torch.cat([torch.arange(N, 2 * N), torch.arange(0, N)]).to(z.device)
    return F.cross_entropy(sim, targets)
num_patches = 196
visible, masked = random_mask_indices(num_patches, mask_ratio=0.75)  # keep 25%
```

## CLIP loss and zero-shot
type: annotated-code
lang: python
from: phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/04-computer-vision/18-open-vocab-clip/code/main.py

```python
sim = logit_scale * image_emb @ text_emb.T       # (N, N)
targets = torch.arange(N, device=sim.device)     # match on the diagonal
l_i = F.cross_entropy(sim, targets)              # image to text
l_t = F.cross_entropy(sim.T, targets)            # text to image
loss = (l_i + l_t) / 2                           # random init: near log(N)
i = F.normalize(model.image_proj(image_feats), dim=-1)
t = F.normalize(model.text_proj(class_text_feats), dim=-1)
pred = (i @ t.T).argmax(dim=-1)                  # one class per image
```

## Triplet loss and recall@K
type: annotated-code
lang: python
from: phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/code/main.py

```python
def triplet_loss(anchor, positive, negative, margin=0.2):
    d_ap = F.pairwise_distance(anchor, positive, p=2)
    d_an = F.pairwise_distance(anchor, negative, p=2)
    return F.relu(d_ap - d_an + margin).mean()
pos_idx, neg_idx = semi_hard_negatives(emb, y)   # hardest positive, semi-hard negative
loss = triplet_loss(emb, emb[pos_idx], emb[neg_idx])
sim = query_emb @ gallery_emb.T                  # cosine on unit vectors
_, top_k = sim.topk(k, dim=-1)
matches = (gallery_labels[top_k] == query_labels[:, None]).any(dim=-1)
matches.float().mean().item()                    # recall@K
```

## Zero-shot classification
type: flow
from: phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/12-multimodal-ai/02-clip-contrastive-pretraining/outputs/skill-clip-zero-shot.md

1. **Các prompt**: viết "một bức ảnh của một {class}" cho mỗi lớp.
2. **Ensemble**: lấy trung bình nhiều template mỗi lớp để thêm 1-3% top-1.
3. **Tháp văn bản**: encode các prompt. `T` có shape (C, d).
4. **Tháp hình ảnh**: encode hình ảnh. `I` có shape (1, d).
5. **Chuẩn hóa**: làm cả hai phía có độ dài đơn vị.
6. **Chấm điểm**: `I @ T.T` cho shape (1, C).
7. **Dự đoán**: argmax cho lớp. Cảnh báo khi điểm top-1 dưới 0.2.

## Tasks in code
type: task-table
span: 2
from: phases/04-computer-vision/17-self-supervised-vision/code/main.py, phases/04-computer-vision/18-open-vocab-clip/code/main.py, phases/04-computer-vision/20-image-retrieval-metric/code/main.py, phases/12-multimodal-ai/02-clip-contrastive-pretraining/code/main.py

| Tác vụ | Mã |
|---|---|
| Contrastive loss trên hai view | `info_nce(z1, z2, tau=0.1)` |
| Teacher DINO với centring | `DinoHead().teacher(x, temp=0.04)` |
| Loss đối xứng CLIP | `clip_loss(i, t, logit_scale)` |
| Các nhãn zero-shot | `zero_shot_classify(model, image_feats, class_text_feats, class_names)` |
| Khai thác các negative bán khó | `semi_hard_negatives(emb, labels, margin=0.2)` |
| Recall tại K | `recall_at_k(query_emb, gallery_emb, query_labels, gallery_labels, k=1)` |
| InfoNCE đối xứng trong Python thuần | `infonce_loss(S)` |
| Loss mỗi cặp SigLIP | `sigmoid_loss(S, bias=0.0)` |

## Defaults and numbers
type: defaults
from: phases/04-computer-vision/17-self-supervised-vision/docs/en.md, phases/04-computer-vision/17-self-supervised-vision/code/main.py, phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| SimCLR `tau` | 0.1 | Thấp hơn sắc hơn, cần nhiều negative hơn |
| Khởi tạo CLIP `tau` | 0.07 | Được học. `logit_scale` bắt đầu tại ln(1/0.07) |
| Batch SimCLR | 512-8192 | Nhiều negative mỗi positive |
| MAE `mask_ratio` | 0.75 | BERT mask 15% token |
| Decoder MAE | 8 lớp, 512 chiều | Encoder chỉ thấy các patch nhìn thấy được |
| DINO EMA m | 0.996 | Teacher là một EMA của student |
| Teacher DINO `temp` | 0.04 | Student `temp` 0.1 |
| Triplet `margin` | 0.2 | Cùng biên cho khai thác bán khó |

## Pick a FAISS index
type: command-table
from: phases/04-computer-vision/20-image-retrieval-metric/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `IndexFlatIP` | Tích trong chính xác. Cosine trên 100k vector |
| `IndexFlatL2` | L2 chính xác, vét cạn, không huấn luyện |
| `IndexIVFFlat` | K ô, tìm kiếm vài ô gần nhất. Cần huấn luyện. 10M |
| `IndexHNSW` | Chỉ mục đồ thị. Nhanh nhất cho nhiều truy vấn. Chỉ mục lớn |
| `IndexIVFPQ` | Thêm product quantisation. 100M+ vector |
| DINOv2 + FAISS | Truy xuất thị giác chung, có sẵn |
| CLIP + FAISS | Các truy vấn là văn bản |
| DINOv2 được fine-tune + FAISS | Truy xuất cá thể, re-ID, thương mại điện tử |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/17-self-supervised-vision/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/12-multimodal-ai/02-clip-contrastive-pretraining/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| InfoNCE thất bại tại batch 32 | Quá ít negative | Batch 512-8192 hoặc một hàng đợi momentum |
| DINO cho một vector hằng | Sụp đổ biểu diễn | Center và sharpen teacher |
| Tác vụ masked quá dễ | Tỷ lệ mask quá thấp | Mask 75% các patch |
| recall@10 cao, recall@1 thấp | Xếp hạng nhiễu | Fine-tune lâu hơn hoặc re-rank |
| Các lân cận gần nhất thay đổi | Cosine và L2 bị trộn | Khớp huấn luyện embedding |
| Tìm kiếm cá thể bỏ lỡ | Các đặc trưng có sẵn | Fine-tune với metric learning |
| Triplet loss gần 0 | Các triplet dễ | Khai thác bán khó |
| Softmax loss chậm trên nhiều GPU | All-gather các embedding | Sử dụng sigmoid loss |

## Questions
type: qa
from: phases/04-computer-vision/17-self-supervised-vision/docs/en.md, phases/04-computer-vision/18-open-vocab-clip/docs/en.md, phases/12-multimodal-ai/02-clip-contrastive-pretraining/docs/en.md

- **Tại sao 75% cho MAE nhưng 15% cho BERT?** Các patch hình ảnh có entropy thấp. Các lân cận tiết lộ các pixel.
- **InfoNCE trên các cặp ngẫu nhiên?** Khoảng log(2N - 1). Đó là 3.4 cho 16 cặp.
- **CLIP loss khi khởi tạo ngẫu nhiên?** Gần log(N). Với N = 8 nó là 2.08.
- **Linear probe hay fine-tune?** Fine-tuning thêm 2-5 điểm. Probe chỉ đo các đặc trưng.
- **Embedding DINOv2?** `outputs.last_hidden_state[:, 0]`, token CLS, 768 chiều.
- **Zero-shot, probe hay fine-tune?** Một probe đánh bại zero-shot trong miền. Fine-tuning có thể làm hại chuyển giao zero-shot.
