# 神经兮兮 · Xixi

**养一只会自己学习的兮兮。它没有奖励、没有预训练，只靠"什么和什么一起出现过"和"惊讶"，在你的 Minecraft 世界里从零长大。**

> 基于 **NodeNeuron 架构**（[论文](https://doi.org/10.5281/zenodo.22975265)，CC BY 4.0）——模组是它在 Minecraft 里的落地实现。

> ⚠️ **安全告示：它真的会挖方块、拆建筑。** 请把兮兮放在远离主基地的独立区域；第一次使用前先备份存档。不想要了就 `/xixi remove <名字>`（会先自动导出脑子）。别把它当宠物放在家里。

---

## 这是什么

兮兮是一只 Minecraft 假人（由 Carpet 提供身体），脑子里是一张只会记**共现**的稀疏图：

- 疼和僵尸一起出现 → 僵尸 ≠ 好东西
- 藤蔓和"爬上去没摔"一起出现 → 藤蔓 = 路
- 按久了弓和"打掉更多血"一起出现 → 蓄力

再叠上一点**随机**（探索）和一次**惊讶焊接**（预料之外的事记得特别牢）。就这样——**没有奖励函数、没有目标、没有预训练**。你喂给它的世界，就是它的全部思想。

**每只兮兮学到的都不一样，因为它活过的是你的世界。**

## 安装

| 组件 | 版本 |
| --- | --- |
| Minecraft | 26.3.x |
| Fabric Loader | 0.20.1+ |
| Fabric API | 0.161.0+26.3 |
| Carpet | 26.3+（实测锚点 26.3+v260915） |
| 神经兮兮 | 0.1.0 |

1. 装 Carpet + Fabric API
2. 把 `xixi-carpet-0.1.0.jar` 丢进 `mods/`
3. 启动

首次启动自动生成 `config/xixi/`。**你只需要认识一个地方：`brains/`（脑子库）。** 其余别乱动，动坏了删掉重养。

懒人版：下载 [整合包](../../releases) 解压即用。

## 领养

```
/xixi spawn 兮兮            ← 从零开始的白纸脑
/xixi spawn 小灰 xhy.brain  ← 带一颗脑子开始（脑子放 brains/）
/xixi list                  ← 看列表
/xixi setspawn 兮兮         ← 把它现在站的位置设为出生点
```

**兮兮属于世界**：每个世界有自己的兮兮。换世界不会带人，脑子想搬家只能 `brain export` → `brain import`。

## 看它在想什么

```
/xixi observe 兮兮          ← 实时看它看见什么、想做什么、说什么
/xixi report 兮兮           ← 成长报告（活几天、死几次、学会了什么概念）
/xixi profile 兮兮 僵尸     ← 问它："僵尸"在你眼里是什么
/xixi meaning 兮兮 僵尸     ← 问它："僵尸"对你的意义
/xixi health 兮兮           ← 体检
```

## 分享脑子

`/xixi brain export 兮兮` → `brains/` 里多一个 `.brain` 文件，发给朋友，他在自己的世界 `brain import` + `spawn` 就能领养你养大的脑子。

`.brain` 是 JSON，可以手改（改完 `/xixi brain reseal` 重盖章）。

## 拧旋钮

```
/xixi config get sigmaAction
/xixi config set sigmaAction 0.6   ← 更爱探索
/xixi config set chatLevel 0       ← 让它闭嘴
```

24 个旋钮，能热的都热。默认值就是开发组养了三周的三只兮兮用的值。

## 常见问题

- **它一直死**：僵尸太多。给它光，给它时间学打架。
- **它不动了**：它在想，或在害怕。`/xixi observe` 看。
- **它拆家**：本来就是。放远点，见安全告示。
- **中文名**：支持（`/xixi spawn "小白"`，命令行里名字带中文时加引号）。
- **进不去/没命令**：确认 Carpet 装了、版本对；单人世界要把 jar 放进对应版本的 mods。

## 原理（可跳读）

神经兮兮的脑 = **共现图 + 乘性混沌扰动 + 惊讶焊接 + 睡眠巩固**。完整架构文档见 [NodeNeuron 论文](https://doi.org/10.5281/zenodo.22975265)（CC BY 4.0）。

一句话：**它只记"一起出现过什么"，用边投票行动，用惊讶加权，用习惯稳定，用随机探索。**

## 致谢与引用

- **基于 NodeNeuron 架构**（xhympg，CC BY 4.0）：
  *NodeNeuron：基于图拓扑与扩散检索的轻量认知模型*，
  DOI: [10.5281/zenodo.22975265](https://doi.org/10.5281/zenodo.22975265)
- [Carpet](https://github.com/gnembon/fabric-carpet) —— 身体层（假人实体/移动/网络），没有它就没有兮兮
- 灵感来自所有相信"智能可以从经历里长出来"的人

## 许可证

- **代码与数据（`LICENSE`）**：MIT
- **文档（`docs/`）**：CC BY 4.0（与 NodeNeuron 论文一致）
