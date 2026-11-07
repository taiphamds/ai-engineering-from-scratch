# Evidence: cheatsheets/jax-vs-pytorch.md

Abbreviations: P03 = phases/03-deep-learning-core. L10 = P03/10-mini-framework, L11 = P03/11-intro-to-pytorch, L12 = P03/12-intro-to-jax. d = docs/en.md. C11 = L11/code/pytorch_intro.py. C12 = L12/code/jax_intro.py.

## Side by side (defaults, 8 rows)
- Vi phân tự động: Autograd dựa trên tape, Các phép biến đổi hàm: L11/d:275
- Thực thi: Eager (các kernel C++), Được trace + biên dịch JIT: L11/d:276
- Mô hình: `nn.Module`, Hàm thuần `f(params, x) -> y`: L12/d:35
- Hỗ trợ TPU: Được cộng đồng bảo trì (torch_xla), Hạng nhất: L12/d:216
- Hỗ trợ GPU: Tốt nhất trong lớp (CUDA native), Tốt (CUDA qua XLA): L12/d:217
- Gỡ lỗi: Dễ (eager, từng dòng), Khó (tracing + biên dịch): L12/d:218
- Tốc độ MLP MNIST: ~0.5s/epoch, ~0.3s/epoch: L11/d:278
- Nhiều thiết bị: `FSDP`, `jax.pmap(f)`: L12/d:39, 221

## Same task, two APIs (defaults, 8 rows)
- Lấy các gradient: `loss.backward()`, `jax.grad(loss_fn)(params, x, y)`: L12/d:36
- Xóa các gradient: `optimizer.zero_grad()`, không cần trong JAX: L11/d:116, L12/d:372
- Cập nhật các tham số: `optimizer.step()`, `optax.apply_updates(params, updates)`: L11/d:212, L12/d:321
- Adam: `torch.optim.Adam(model.parameters(), lr=1e-3)`, `optax.adam(learning_rate=1e-3)`: L11/d:427, L12/d:336
- Batch qua các ví dụ: `for x in batch:`, `jax.vmap(f)`: L12/d:38
- Giữ các tham số: `model.parameters()`, pytree bất biến của các mảng: L12/d:40
- Đặt seed ngẫu nhiên: `torch.manual_seed`, `jax.random.PRNGKey(42)`: L12/d:233, 238
- Lưu các trọng số: `torch.save(model.state_dict(), "model.pt")`, `checkpointer.save('/tmp/model', params)`: L11/d:475, L12/d:467

## Two execution models (architecture, 8 nodes, 6 edges)
- model(x) chạy ngay, eager: L11/d:35
- Tape ghi từng thao tác: L11/d:103
- loss.backward() phát lại tape theo chiều ngược: L11/d:103
- optimizer.step() cập nhật các tham số: L11/d:212
- Hàm thuần f(params, x) -> y: L12/d:35
- jax.grad trả về một hàm gradient: L12/d:74
- jax.jit trace ở lần gọi đầu: L12/d:98
- Mã máy hợp nhất XLA: L12/d:98, 491
- các cạnh .grad: L11/d:110, trace được giao cho XLA: L12/d:98

## One JAX training step (flow, 7 steps)
1. random.split(key, 3), jnp.sqrt(2.0 / 784): C12:18-19, L12/d:272-273, 293
2. opt_state = optimizer.init(params): C12:81, L12/d:344
3. jax.value_and_grad trả về loss và các gradient trong một lượt: C12:59, L12/d:331
4. optimizer.update cho các cập nhật và opt_state: C12:60
5. optax.apply_updates trả về các tham số mới: C12:61, L12/d:372
6. lần gọi đầu trace và biên dịch thành XLA, epoch đầu chậm: L12/d:98, 370
7. các lần gọi sau bỏ qua Python, các epoch 2-10 nhanh, độ chính xác kiểm thử ~97%: L12/d:100, 370

## PyTorch: MNIST MLP loop (annotated-code, 13 lines)
- MNISTModel().to(device), 784 -> 256 -> 128 -> 10: L11/d:425, 337
- nn.CrossEntropyLoss() nhận các logit thô: L11/d:426, 169, 357
- torch.optim.Adam(model.parameters(), lr=1e-3): L11/d:427
- for epoch in range(10): L11/d:436
- model.train(), các lớp dropout: L11/d:367, 346
- thân vòng lặp images.to(device), zero_grad, model, criterion, backward, step: L11/d:371-377
- zero_grad vì các gradient tích lũy: L11/d:116
- backward phát lại tape: L11/d:103
- torch.save(model.state_dict(), "mnist_mlp.pt"), ~97.8%: L11/d:449, 454

## JAX: MNIST MLP loop (annotated-code, 14 lines)
- optax.adam(learning_rate=1e-3): C12:54
- thân @jax.jit train_step: C12:57-62
- jit biên dịch thành XLA: L12/d:331
- random.PRNGKey(0), init_params(key), optimizer.init(params): C12:79-81
- params là một pytree dict lồng nhau: L12/d:293
- for epoch in range(n_epochs), random.split, random.permutation: C12:86-88
- lần gọi train_step mỗi batch, batch_size 128: C12:83, 98

## JAX transforms (task-table, 8 rows)
- jax.grad(f): L12/d:70
- jax.grad(jax.grad(f)): L12/d:79
- jax.vmap(predict, in_axes=(None, 0)): L12/d:126
- jax.vmap(jax.grad(loss_fn), in_axes=(None, 0, 0)): L12/d:134
- jax.pmap(train_step, axis_name='devices'): L12/d:142
- jax.tree.map(lambda p, g: p - lr * g, params, grads): L12/d:164
- a = a.at[0].set(5): L12/d:58
- optax.chain(optax.clip_by_global_norm(1.0), optax.adam(1e-3)): L12/d:485

## Install and run (command-table, 7 rows)
- pip install jax jaxlib optax flax: L12/d:439
- pip install jax[cuda12] cho GPU: L12/d:442-445
- pip install jax[tpu] -f <url> cho TPU trên Google Cloud: L12/d:448-451
- XLA_PYTHON_CLIENT_PREALLOCATE=false, cấp phát trước 75%: L12/d:460
- jax.debug.print() bên trong JIT: L12/d:458
- fast_fn(x).block_until_ready() trước khi bộ đo thời gian dừng: C12:163-166
- torch.load("model.pt", weights_only=True): L11/d:478

## Gotchas (troubleshooting, 6 rows)
- Expected all tensors to be on the same device, di chuyển đến một thiết bị: L11/d:73
- softmax vào CrossEntropyLoss cho các gradient sai âm thầm, truyền các logit thô: L11/d:169
- lần gọi JIT đầu chậm, warmup trước benchmark: L12/d:456
- if x > 0 trên một mảng được trace, dùng jax.lax.cond: L12/d:108, 112
- các vòng lặp Python bên trong JIT, dùng jax.lax.scan hoặc jax.lax.fori_loop: L12/d:457
- a[0] = 5 không được phép, a = a.at[0].set(5): L12/d:58

## Use X when (tips, 6 bullets)
- dùng PyTorch trừ khi bạn có một lý do cụ thể để dùng JAX: L12/d:226
- print(), pdb, breakpoint() hoạt động trong PyTorch: L11/d:280, 35
- tạo nguyên mẫu nhanh hơn (biến đổi tại chỗ và chạy), hệ sinh thái HuggingFace: L12/d:222, 219
- JAX cho quyền truy cập TPU: L12/d:226
- JAX cho các gradient theo từng ví dụ: L12/d:226
- JAX cho huấn luyện nhiều thiết bị ở quy mô khổng lồ: L12/d:226

## Questions (qa, 5 bullets)
- biên dịch JIT yêu cầu các hàm thuần, cùng các đầu vào cho cùng các đầu ra: L12/d:42
- jax.grad trả về một hàm, không có đồ thị được lưu trên các tensor, không có .zero_grad(): L12/d:74, 372
- lưu state_dict(), đối tượng mô hình dùng pickle và hỏng khi refactor: L11/d:482
- torch.no_grad() vô hiệu hóa autograd và giảm bộ nhớ: L11/d:402
- Sequential, Adam, zero_grad, backward, step, train, eval ánh xạ một-một: L10/d:671
