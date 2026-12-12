# Seria 的动作补丁

针对 [LangCore Live2D Studio · bfff908](https://github.com/Misakago/langcore-live2d-studio/tree/bfff90880b38b0b2d6ed26f7e643dcc3e6d126b6) 的本地改动。补丁修改参数类型、配置解析与 WebGL 渲染器。它不添加角色，也不替换上游默认角色。

## 在独立工作目录验证

在本仓库根目录执行下列命令。目标目录 `../langcore-seria-test` 应当尚不存在。

```sh
git clone https://github.com/Misakago/langcore-live2d-studio.git ../langcore-seria-test
git -C ../langcore-seria-test checkout --detach bfff90880b38b0b2d6ed26f7e643dcc3e6d126b6
git -C ../langcore-seria-test apply --check ../seria-live2d/patches/seria-motion.patch
git -C ../langcore-seria-test apply ../seria-live2d/patches/seria-motion.patch
cd ../langcore-seria-test
npm install
npm run build
```

如果本仓库目录名称不是 `seria-live2d`，请相应修改两条补丁路径。使用自己的角色时，按需在 `rig.json` 的对应部件上添加参数。

## 四个可选字段

| 字段 | 取值方式 | 检查动作 |
| --- | --- | --- |
| `rootLockY` | 递增的两个画布 Y 坐标。从上往下逐渐释放头部绑定。 | 左右转头，观察刘海根部有无缝隙。 |
| `torsoPinY` | 递增的两个画布 Y 坐标。逐渐跟随 `jacket_torso`，需要该图层。 | 头身向相反方向倾斜，观察辫尾与披肩。 |
| `tipSwing` | 支点下方的附加摆角，以弧度计，解析时限制在 −0.5 至 0.5。 | 快速改变朝向再停下，比较发梢、缎带和吊坠的回摆。 |
| `lidLineY` | 闭眼时眼睑接触线的画布 Y 坐标。同一只眼的相关图层共用此值。 | 单眼缓慢闭合，同时把视线移向外侧。 |

这是 Seria 编发下段的字段示例。数值对应模型画布坐标，不能直接套用 PSD 像素坐标。

```json
{
  "rootLockY": [212.33, 342.21],
  "torsoPinY": [265.98, 388.52],
  "tipSwing": 0.045
}
```

修改者为 [YOUTH368](https://github.com/YOUTH368)，修改日期为 2026-12-12。上游源码归 Misakago 与相关贡献者所有。补丁沿用 [GNU AGPL v3](../LICENSE)。
