---
id: jax-vs-pytorch
title: JAX against PyTorch
code: JP
subtitle: Autograd tape eager so với các hàm thuần được trace, biên dịch. Cùng MLP MNIST trong cả hai, với các API và điểm dễ mắc lỗi.
hue: 280
sources: phases/03-deep-learning-core/10-mini-framework, phases/03-deep-learning-core/11-intro-to-pytorch, phases/03-deep-learning-core/12-intro-to-jax
source_hash: 74354f7a9889b59d
---

## Side by side
type: comparison
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

| Yếu tố | PyTorch | JAX |
|---|---|---|
| Vi phân tự động | Autograd dựa trên tape | Các phép biến đổi hàm |
| Thực thi | Eager (các kernel C++) | Được trace + biên dịch JIT |
| Mô hình | `nn.Module` | Hàm thuần: `f(params, x) -> y` |
| Hỗ trợ TPU | Được cộng đồng bảo trì (torch_xla) | Hạng nhất |
| Hỗ trợ GPU | Tốt nhất trong lớp (CUDA native) | Tốt (CUDA qua XLA) |
| Gỡ lỗi | Dễ (eager, từng dòng) | Khó (tracing + biên dịch) |
| Tốc độ (MLP MNIST) | ~0.5s/epoch | ~0.3s/epoch |
| Nhiều thiết bị | `FSDP` | `jax.pmap(f)` |

## Same task, two APIs
type: comparison
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

| Tác vụ | PyTorch | JAX |
|---|---|---|
| Lấy các gradient | `loss.backward()` | `jax.grad(loss_fn)(params, x, y)` |
| Xóa các gradient | `optimizer.zero_grad()` | Không cần. Các gradient là các giá trị trả về |
| Cập nhật các tham số | `optimizer.step()` | `optax.apply_updates(params, updates)` |
| Adam | `torch.optim.Adam(model.parameters(), lr=1e-3)` | `optax.adam(learning_rate=1e-3)` |
| Batch qua các ví dụ | `for x in batch:` | `jax.vmap(f)` |
| Giữ các tham số | `model.parameters()` | Pytree bất biến của các mảng |
| Đặt seed ngẫu nhiên | `torch.manual_seed` | `jax.random.PRNGKey(42)` |
| Lưu các trọng số | `torch.save(model.state_dict(), "model.pt")` | `checkpointer.save('/tmp/model', params)` |

## Two execution models
type: architecture
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

```arch
node | call | 1,1 | model(x) | runs now, eager | process
node | tape | 2,1 | Tape | records each op | store
node | bwd | 3,1 | loss.backward() | replays tape in reverse
node | step | 4,1 | optimizer.step() | mutates params
node | fn | 1,2 | Pure function | f(params, x) -> y
node | grad | 2,2 | jax.grad | returns a grad function
node | jit | 3,2 | jax.jit | traces on first call
node | xla | 4,2 | XLA | fused machine code | gpu
edge | call | tape | ops
edge | tape | bwd |
edge | bwd | step | .grad
edge | fn | grad |
edge | grad | jit |
edge | jit | xla | trace
```

## One JAX training step
type: flow
from: phases/03-deep-learning-core/12-intro-to-jax/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/code/jax_intro.py

1. **init_params**: `random.split(key, 3)` cho ba khóa. Thang He là `jnp.sqrt(2.0 / 784)`.
2. **optimizer.init**: `opt_state = optimizer.init(params)` giữ trạng thái Adam.
3. **jax.value_and_grad**: trả về loss và các gradient trong một lượt.
4. **optimizer.update**: chuyển các gradient thành các cập nhật và một `opt_state` mới.
5. **optax.apply_updates**: trả về các tham số mới. Không có gì bị biến đổi tại chỗ.
6. **Lần gọi đầu tiên**: JAX trace `train_step` và biên dịch nó thành XLA. Epoch đầu chậm.
7. **Các lần gọi sau**: bỏ qua Python. Các epoch 2-10 nhanh. 10 epoch cho độ chính xác kiểm thử ~97%.

## PyTorch: MNIST MLP loop
type: annotated-code
lang: python
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/11-intro-to-pytorch/code/pytorch_intro.py

```python
model = MNISTModel().to(device)                  # 784, 256, 128, 10
criterion = nn.CrossEntropyLoss()                # takes raw logits
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
for epoch in range(10):
    model.train()                                # dropout on
    for images, labels in train_loader:
        images, labels = images.to(device), labels.to(device)
        optimizer.zero_grad()                    # grads accumulate
        outputs = model(images)
        loss = criterion(outputs, labels)
        loss.backward()                          # replays the tape
        optimizer.step()
torch.save(model.state_dict(), "mnist_mlp.pt")   # ~97.8% test accuracy
```

## JAX: MNIST MLP loop
type: annotated-code
lang: python
from: phases/03-deep-learning-core/12-intro-to-jax/code/jax_intro.py, phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

```python
optimizer = optax.adam(learning_rate=1e-3)
@jax.jit                                           # compile to XLA
def train_step(params, opt_state, x, y):
    loss, grads = jax.value_and_grad(loss_fn)(params, x, y)
    updates, opt_state = optimizer.update(grads, opt_state, params)
    params = optax.apply_updates(params, updates)
    return params, opt_state, loss                 # new state out
key = random.PRNGKey(0)
params = init_params(key)                          # nested dict pytree
opt_state = optimizer.init(params)
for epoch in range(n_epochs):
    key, subkey = random.split(key)                # new key each epoch
    perm = random.permutation(subkey, len(X_train))
    params, opt_state, loss = train_step(params, opt_state, xb, yb)  # batch_size 128
```

## JAX transforms
type: task-table
span: 2
from: phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

| Tác vụ | Mã |
|---|---|
| Lấy đạo hàm một hàm | `jax.grad(f)` |
| Đạo hàm bậc hai | `jax.grad(jax.grad(f))` |
| Batch một hàm một ví dụ | `jax.vmap(predict, in_axes=(None, 0))` |
| Các gradient theo từng ví dụ | `jax.vmap(jax.grad(loss_fn), in_axes=(None, 0, 0))` |
| Chia batch trên các thiết bị | `jax.pmap(train_step, axis_name='devices')` |
| Cập nhật mọi lá | `jax.tree.map(lambda p, g: p - lr * g, params, grads)` |
| Đặt một phần tử | `a = a.at[0].set(5)` |
| Cắt, rồi Adam | `optax.chain(optax.clip_by_global_norm(1.0), optax.adam(1e-3))` |

## Install and run
type: command-table
from: phases/03-deep-learning-core/12-intro-to-jax/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/code/jax_intro.py, phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `pip install jax jaxlib optax flax` | Cài JAX, Optax và Flax |
| `pip install jax[cuda12]` | Cài JAX với hỗ trợ GPU |
| `pip install jax[tpu] -f <url>` | Cài JAX cho TPU trên Google Cloud |
| `XLA_PYTHON_CLIENT_PREALLOCATE=false` | Ngăn việc cấp phát trước 75% bộ nhớ GPU |
| `jax.debug.print()` | In bên trong một hàm được JIT |
| `fast_fn(x).block_until_ready()` | Chờ kết quả trước khi bạn dừng một bộ đo thời gian |
| `torch.load("model.pt", weights_only=True)` | Nạp một state dict được lưu |

## Gotchas
type: troubleshooting
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `Expected all tensors to be on the same device` | Mô hình và batch trên các thiết bị khác nhau | Di chuyển cả hai bằng `.to(device)` |
| Các gradient sai và không có lỗi | Đầu ra softmax vào `CrossEntropyLoss` | Truyền các logit thô |
| Bước đầu chậm | JIT biên dịch ở lần gọi đầu tiên | Warmup trước khi bạn benchmark |
| `if x > 0` thất bại bên trong JIT | Luồng điều khiển phụ thuộc vào một giá trị được trace | Dùng `jax.lax.cond` |
| Vòng lặp Python bên trong JIT chậm | Lặp trên các mảng JAX | Dùng `jax.lax.scan` hoặc `jax.lax.fori_loop` |
| `a[0] = 5` thất bại | Các mảng JAX bất biến | Viết `a = a.at[0].set(5)` |

## Use X when
type: tips
from: phases/03-deep-learning-core/12-intro-to-jax/docs/en.md, phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

- Dùng PyTorch trừ khi bạn có một lý do cụ thể để dùng JAX.
- Dùng PyTorch để gỡ lỗi từng dòng. `print()`, `pdb` và `breakpoint()` hoạt động.
- Dùng PyTorch để tạo nguyên mẫu nhanh và cho hệ sinh thái HuggingFace.
- Dùng JAX khi bạn có quyền truy cập TPU.
- Dùng JAX cho các gradient theo từng ví dụ.
- Dùng JAX cho huấn luyện nhiều thiết bị ở quy mô khổng lồ.

## Questions
type: qa
from: phases/03-deep-learning-core/10-mini-framework/docs/en.md, phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/12-intro-to-jax/docs/en.md

- **Tại sao JAX cần các hàm thuần?** Biên dịch JIT yêu cầu chúng. Cùng các đầu vào cho cùng các đầu ra.
- **Tại sao không có `zero_grad` trong JAX?** `jax.grad` trả về các gradient dưới dạng các giá trị. Các tensor không lưu đồ thị.
- **Tại sao lưu `state_dict()`, không phải mô hình?** Đối tượng mô hình dùng pickle. Pickle hỏng khi bạn refactor.
- **Tại sao `torch.no_grad()` trong eval?** Nó vô hiệu hóa autograd. Mức dùng bộ nhớ giảm.
- **Điều gì ánh xạ từ mini framework?** `Sequential`, `Adam`, `zero_grad`, `backward`, `step`, `train`, `eval`.
