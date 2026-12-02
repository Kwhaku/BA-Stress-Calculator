# 断箭 · 压制计算器 / Broken Arrow · Stress Calculator

《断箭》（Broken Arrow）**v1.3.0（build 27034064）** 的 **压制（Stress）计算器**：选目标与弹药，算单发 ΔS、进惊恐/恐慌需要几发、打死需要几发、恢复时间。

- **在线版**：https://kwhaku.github.io/BA-Stress-Calculator/
- 离线版：[`压制计算器.html`](压制计算器.html)（4.14 MB，单文件，双击即用，不联网；2026-12-02 v3）
- 语言：简体中文

## 2026-12-02 v3 更新

- **变体整合**：改型不再单独占列表，选基型后用「改型」下拉切换（只手工归组 CV-9035 Mk3/Mk4；**Leopard 2A7/2A8 是独立单位，2A7 为战役限定，不并入**；Airborne 等按数据链接）→ 454 个基型 + 58 个改型
- **目标分类加「其他/剧情」**：Zubr、Arleigh Burke、Miller、军官、僵尸等 28 台
- **弹药类别加「坦克炮」**（Round 149 条，原来都落在「其他」）；弹药图标改为炮弹优先
- **修动能弹 0 伤害判定**：`armor ≥ 2×pen` 时伤害 0（10% 保底只用于 `0 < d < 0.1×base`）
- **v3.1**：修「显示改型」勾选后目标列表不刷新（现在 454 ⇄ 512 实时切换）
- **v3.2**：Leopard 2A7/2A8 恢复为独立单位（2A7 战役限定，不是 A8 的改型）

## 它能算什么

- 选目标（453 个基型 + 59 个改型：坦克 / 步兵 / 载具 / 飞机…），自动显示 HP、MaxStress、热甲/动甲；支持改型、装甲包（改件）切换
- 选弹药（641 条，可搜索；类别筛选（含坦克炮）+ 按载具过滤 + HUD 名）
- 命中面（前/侧/后/顶）、命中距离（AoE 压制衰减）、直射距离（动能弹穿深衰减）、步兵护甲（自动带入）、手动装甲覆盖
- 输出：单发实际伤害、单发 ΔS、进惊恐/恐慌发数、打死发数、逐发累计表、恢复估算
- 步兵目标自动套用受伤倍率 M（可关闭），阈值自动切 400/800
- 内置参考表（武器族压制值 / 典型弹药发数）与状态效果表

## 公式（数据与反汇编依据）

```
伤害：
  步兵统一 HEAT      dmg = base × pen² / (pen² + armor²)
  载具 动能(Kinetic) pen ≥ armor ? base
                     : d = base × (2 − armor/pen)；d ≤ 0 → 0；否则 max(d, 0.1×base)
  载具 破甲(HEAT)    dmg = base × pen² / (pen² + armor²)
  载具 Ignore        dmg = base
  穿深随距离衰减：span = 2 × (GroundRange − MinimalRange) 米；
  破甲弹不随距离衰减。

压制：ΔS = (伤害 ÷ HP) × 1000 + StressDamage × f
      f = NoDamageFalloff ? 1 : clamp01(1 − d / StressAOERadius)
      d = max(0, 命中距离 − 目标半径)

阈值：载具/其它 500 惊恐 / 800 恐慌；步兵 400 / 800
步兵受伤倍率：M = F + p × 存活人数（平静/惊恐 0.36+0.02N；恐慌 0.10+0.10N）
生效倍率：M_eff = M + (1 − M) × IgnoreCover（弹药无视掩体）
恢复：每秒 −(1 + floor(t))
```

## 数据来源与证据等级

- **已核实**：单位 / 弹药数值（游戏 v1.3.0 / build 27034064 解包）；公式与阈值（反汇编 + frida 运行时实测）；步兵受伤倍率 M 公式；动能弹 `d≤0→0`（`DamageFormulaKinetic` RVA `0x7D5F30`）
- **推断**：燃烧弹 DoT 结算 tick 间隔约 0.5 秒
- **未验证**：步兵压制的部分数值（结论卡已标「仅解包无实测」）；大规模游戏内对照

## 重建

```
python extract_stress_data.py   # 解包库 → stress_data.json
python build_stress_calc.py     # stress_data.json + 模板 → 压制计算器.html
```
