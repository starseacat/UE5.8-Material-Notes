# 法线函数 MF_SetTextureNormal：兼容平台法线格式，并调节凹凸强弱

这是一个材质函数（Material Function）：把一张蓝色法线贴图的 RGB 三维向量接进来，先按平台（DirectX / OpenGL）把 Y 方向正负翻转正确，再按强度参数缩放凹凸强弱，最后输出给材质的 Normal。

- 输入：`TextureRGB (Vector3)` 法线 RGB、`NormalIntensity (Scalar)` 凹凸强度、`IsOpenGL? (StaticBool)` 平台标记。
- 输出：`Result` 处理后的三维法线向量。

![MF_SetTextureNormal 函数内部节点](images/mf-set-texture-normal.png)

## 一、逐节点官方解释＋大白话

### 1. Texture Sample（纹理采样）

- 官方定义：按 UV 采样一张纹理，输出 RGBA 颜色。
- 大白话：把蓝色法线贴图的数据读出来，它的 RGB 是一个三维向量，送进函数的进料口。
- 本图设置：UVs 接 TexCoord[0]，Tex 放法线贴图资源。

### 2. Input TextureRGB (Vector3)（函数三维向量输入）

- 官方定义：材质函数的三维向量输入引脚，外部把数据接进函数内部。
- 大白话：函数的进料口，外面那条法线 RGB 从这里进函数。

### 3. BreakOutFloat3Components（拆分三维向量）

- 官方定义：把一个 Float3 向量拆成 R、G、B 三个独立标量。
- 大白话：把 `(X, Y, Z)` 拆成三根单独的线；拆开是因为后面要单独翻转 Y 分量，不能整根一起动。

### 4. Constant（-1）＋ Multiply（Y 分量翻转）

- 官方定义：Constant 输出一个浮点常量；Multiply 两个输入逐通道相乘，输出 A × B。
- 大白话：G（Y）分量乘以 -1，把 Y 的正负翻转。法线贴图分 DirectX 和 OpenGL 两种存储习惯，Y 方向上下相反；格式不对时，凹凸会上下颠倒。

### 5. Append（拼回二维向量）

- 官方定义：把多个标量拼成一个多通道向量（两通道取前两个）。
- 大白话：把原来的 R（X）和翻转后的 G（Y）重新拼成一组 `(X, Y)`。

### 6. Static Bool ＋ Input IsOpenGL? ＋ Switch（平台二选一）

- 官方定义：Static Bool 提供编译期确定的布尔值；Switch 节点按 Value 输入的布尔值，在 True 和 False 两个输入间选择输出。
- 大白话：`IsOpenGL?` 为 true 取翻转后的结果，为 false 保留原始 Y。这样同一个函数同时兼容两种法线格式，不用为每个平台各做一套。

### 7. Append（另一路拼二维）

- 官方定义：把两个标量拼成双通道向量。
- 大白话：未翻转那一路的 R、G 也拼成一组 `(X, Y)`，交给 Switch 选择走哪一路。

### 8. Mask (R,G) ／ Mask (B)（拆出 XY 和 Z）

- 官方定义：Component Mask 从输入向量中选取指定通道子集输出（勾选 R/G/B/A）。
- 大白话：一路取出 X、Y 两个分量，另一路单独把 Z 分量摘出来。

### 9. Input NormalIntensity (Scalar) ＋ Multiply（强度缩放 XY）

- 官方定义：标量参数输入；Multiply 逐通道相乘。
- 大白话：X、Y 乘以法线强度。强度 1 保持原凹凸，大于 1 更夸张，小于 1 更平缓。**Z 不乘强度，保留原值。**

### 10. Append（拼回完整三维向量）→ Output Result

- 官方定义：把多个分量拼回完整三维向量；Output 是函数输出引脚。
- 大白话：把乘过强度的 X/Y 和原始 Z 拼回完整三维向量，从 Result 输出给材质的 Normal。

## 二、为什么要拆两个 Mask

X、Y 要乘强度，Z 不能乘。如果把整个向量一起乘强度，Z 也被缩放，法线就不再是单位方向向量，朝向会被压歪，光影出错。所以必须把 Z 摘出来，单独走一条不参与乘法的路。

## 三、连接顺序与目的（在材质里怎么调用）

第一步，Texture Sample 采样蓝色法线贴图，输出 RGB 接函数的 `TextureRGB`——把法线数据送进函数。

第二步，`NormalIntensity` 给一个凹凸强度（图中默认 1.0）——控制表面起伏强弱。

第三步，`IsOpenGL?` 按目标平台勾选——决定 Y 要不要翻转。

第四步，函数 `Result` 接材质主节点的 Normal——处理好的法线交给材质显示凹凸。

## 四、注意事项

- **法线贴图采样要关闭 sRGB**：法线是线性数据，开了 sRGB 会偏色。
- 强度 1 保持原样；大于 1 凹凸更夸张，小于 1 更平缓。
- 函数输入的是法线 RGB，不要把法线贴图当颜色接 BaseColor。
- Z 分量不参与强度缩放，这样输出的法线仍是单位方向向量。
- 这个函数只处理"法线格式 + 强度"，不负责把表面顶出去；真正改轮廓起伏要靠 WorldPositionOffset（WPO）。

## 五、快捷键与搜索方式

- BreakOutFloat3Components：搜索 BreakOutFloat3Components，类别向量操作（Vector Ops）。
- Multiply：快捷键 M，类别数学（Math）。
- Append：搜索 Append，类别向量操作（Vector Ops）。
- Switch：搜索 StaticSwitch（或 Switch），类别工具（Utility）。
- Component Mask：搜索 ComponentMask，类别向量操作（Vector Ops）。
- Static Bool：搜索 StaticBool，类别常量（Constants）。

**一句话总结：** MF_SetTextureNormal ＝ 拆向量 → 按平台翻 Y → 拆出 XY 和 Z → 只给 XY 乘强度 → 拼回输出；核心是"兼容两种法线格式，只调 XY 凹凸、不动 Z"。
