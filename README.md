# 断箭 · 压制计算器 / Broken Arrow · Stress Calculator

《断箭》正式服 **v1.3.0（build 27085931）** 的压制计算器：选目标与弹药，算单发 ΔS、进惊恐/恐慌需要几发、打死需要几发、恢复时间。

- 在线版：https://kwhaku.github.io/BA-Stress-Calculator/
- 离线版：`压制计算器.html`（单文件，双击即用，不联网）
- 语言：简体中文

## 2026-12-09 v4.1

- 弹药类别细分：步兵步枪 / 自动步枪 / 射手步枪 / 狙击步枪 / 手枪 / 霰弹枪 / 步兵机枪 / 载具机枪 / 加特林 / 自动榴弹发射器 / 枪挂榴弹 / 榴弹等
- 「按载具过滤」改为输入框，输入载具名实时过滤，保留原滚动列表
- 右下公式说明改为分条公式卡，补全 AoE、楼内 M、穿深衰减、步兵 HEAT、护甲系数
- 数据对齐：**532 单位 / 637 弹药**

## 公式

```
伤害：
  步兵统一 HEAT：dmg = base × pen² / (pen² + armor²)
  载具 动能：pen ≥ armor ? base : base × max(2 − armor/pen, 0.1)
  载具 破甲：base × pen² / (pen² + armor²)
压制：ΔS = (伤害 ÷ HP) × 1000 + StressDamage × f
```

## 数据来源

正式服 build 27085931 解包（03_Ammunitions / 00_Units）；机制：反汇编 + 运行时实测。
