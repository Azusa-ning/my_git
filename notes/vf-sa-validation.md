# VF+SA 模型训练后验证思路

## 验证流程

**加载模型** → 用 VF/SA 条件生成 SDF
**从生成的 SDF 算回 VF/SA** → 跟输入的 target 值对比
**画 scatter plot** → target vs actual，看相关性

VF 从 SDF 直接算（体素占比），SA 需要 marching cubes 算表面积。

---

## 验证步骤

### 第一步：基础生成
- 指定目标 VF（如 0.7）和 SA（如 3000）
- 用模型生成 20~50 个 SDF
- 可视化看是否合理

### 第二步：定量验证
- 取 test split 的 697 个 MOF，用它们的真实 VF/SA 作为条件
- 一一生成 SDF
- 从生成的 SDF **算回** VF 和 SA
- 画 scatter plot：target vs computed

### 第三步：统计
- 算 MAE、R²
- 看模型是否学到了 VF/SA → SDF 的映射

---

## 改动清单（基于 demo_H2.ipynb）

| 位置 | 改动 |
|------|------|
| Cell 3 | MOFFUSIONH2Opt → 新建 MOFFUSIONVFSAOpt（或在 demo_util.py 加） |
| Cell 4 | ckpt_path → 指向你的 VF+SA checkpoint |
| Cell 6 | target → target1 + target2 |

---

## 时间估算

| 步骤 | 耗时 |
|------|------|
| 生成 697 个 SDF（DDIM 200 步） | ~5 分钟 |
| 计算 VF（纯 numpy） | <1 秒 |
| 计算 SA（marching cubes × 697） | ~3 分钟 |
| 画图 | 1 秒 |
| **总计** | **~10 分钟** |

三步一个 notebook 全搞定。训练完后直接在 demo_util.py 加个 MOFFUSIONVFSAOpt 类，然后复制 demo_H2.ipynb 改那 3 处就行。
